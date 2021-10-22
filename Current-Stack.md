# @imothees current stack

## Backend

**Language** [Rust](https://www.rust-lang.org/)

**Framework** [Rocket](https://rocket.rs/)

**Libraries**

* [DB: Diesel](https://diesel.rs/)
* [Auth: Oauth2](https://docs.rs/rocket_oauth2/)
* [Graphql: Juniper](https://graphql-rust.github.io/)
* [Templating: Tera](https://tera.netlify.app/)

## Frontend

**Language** [TypeScript](https://www.typescriptlang.org/)

**Framework** [React](https://reactjs.org/)

## Project Setup

### Env variables

`SCAFFOLD_PROJECT="your_project_name"`

### Database

`CREATE DATABASE $SCAFFOLD_PROJECT`

### Cargo

`cargo new $SCAFFOLD_NAME --bin`

```
cat <<EOT >> Cargo.toml
rocket = "0.5.0-rc.1"
diesel = { version = "1.4.4", features = ["postgres"] }
juniper = "0.15"
juniper_rocket = "0.8.0"

[dependencies.rocket_sync_db_pools]
version = "0.1.0-rc.1"
default-features = false
features = ["diesel_postgres_pool"]

[dependencies.rocket_dyn_templates]
version = "0.1.0-rc.1"
features = ["tera"]
EOT
```

```
cat <<EOT > Rocket.toml
[default]
template_dir = "templates"

[global.databases]
pg = { url = "" }

EOT
```

### Diesel

```
cat <<EOT > .env
DATABASE_URL=postgres://localhost/$SCAFFOLD_PROJECT
ROCKET_DATABASES='{pg={url="postgres://localhost/$SCAFFOLD_PROJECT"}}'
EOT
```

`diesel setup`

### Rocket

```
cat <<EOT > db.rs
use rocket_sync_db_pools::{database, diesel};

#[database("pg")]
pub struct Conn(diesel::PgConnection);

EOT
```

```
cat <<EOT > main.rs
#[macro_use]
extern crate rocket;

use rocket_dyn_templates::{Engines, Template};

mod db;
mod graphql;
mod middleware;
mod routes;

#[launch]
fn rocket() -> _ {
  rocket::build()
    .attach(db::Conn::fairing())
    .attach(Template::custom(|engines: &mut Engines| {
      engines.tera.register_function("assets", middleware::assets);
    }))
    .manage(graphql::schema::create_schema())
    .mount(
      "/",
      routes![
        routes::index,
        graphql::routes::graphiql,
        graphql::routes::get_graphql_handler,
        graphql::routes::post_graphql_handler
      ],
    )
}

EOT
```

```
cat <<EOT > routes.rs
use rocket::serde::Serialize;
use rocket_dyn_templates::Template;

#[derive(Serialize)]
#[serde(crate = "rocket::serde")]
struct TemplateContext<'r> {
  title: &'r str,
}

#[get("/")]
pub fn index() -> Template {
  Template::render("index", &TemplateContext { title: "Hello" })
}

EOT
```

`mkdir middleware graphql`

```
cat <<EOT > middleware/mod.rs
use rocket_dyn_templates::tera::{from_value, to_value, Error, Result, Value};
use std::collections::HashMap;

// Asset handler
pub fn assets(args: &HashMap<String, Value>) -> Result<Value> {
  let filetype = match args.get("filetype") {
    Some(val) => match from_value::<String>(val.clone()) {
      Ok(v) => v,
      Err(_) => {
        return Err(Error::msg(format!(
          "Function `assets` received filetype={} but `filetype` can only be a string",
          val
        )));
      }
    },
    None => {
      return Err(Error::msg(
        "Function `assets` didn't receive a `filetype` argument",
      ))
    }
  };

  let mut res = vec![];

  if filetype == "css" {
    if rocket::Config::default().profile == "debug" {}
  }
  if filetype == "js" {
    if rocket::Config::default().profile == "debug" {
      res.push("//localhost:8080/app.js".to_string())
    }
  }
  return Ok(to_value(res).unwrap());
}

EOT
```

```
cat <<EOT > graphql/mod.rs
pub mod routes;
pub mod schema;

EOT
```

```
cat <<EOT > graphql/routes.rs
use crate::db;
use crate::graphql::schema::{Context, Schema};
use rocket::{response::content, Rocket, State};

#[rocket::get("/graphql")]
pub fn graphiql() -> content::Html<String> {
  juniper_rocket::graphiql_source("/graphql", None)
}

#[rocket::get("/graphql?<request>")]
pub fn get_graphql_handler(
  conn: db::Conn,
  request: juniper_rocket::GraphQLRequest,
  schema: &State<Schema>,
) -> juniper_rocket::GraphQLResponse {
  let ctx = Context {};
  request.execute_sync(&*schema, &ctx)
}

#[rocket::post("/graphql", data = "<request>")]
pub fn post_graphql_handler(
  conn: db::Conn,
  request: juniper_rocket::GraphQLRequest,
  schema: &State<Schema>,
) -> juniper_rocket::GraphQLResponse {
  let ctx = Context {};
  request.execute_sync(&*schema, &ctx)
}

EOT
```

```
cat <<EOT > graphql/schema.rs
use juniper::{
    graphql_object, EmptyMutation, EmptySubscription, FieldResult, GraphQLEnum, GraphQLInputObject,
    GraphQLObject, ScalarValue,
};

#[derive(GraphQLObject)]
#[graphql(description = "A user of the platform")]
struct User {
    id: String,
    name: String,
    email: String,
}

pub struct Context {}

impl juniper::Context for Context {}

pub struct Query;

#[graphql_object(
    context = Context,
)]
impl Query {
    fn api_version() -> &'static str {
        "0.1"
    }

    #[graphql(description = "Retrieve a list of resources")]
    fn me(_context: &Context) -> FieldResult<String> {
        Ok("It's me".to_string())
    }
}

// pub struct Mutation;

// #[graphql_object(
//     context = Context,
// )]
// impl Mutation {}

pub type Schema =
    juniper::RootNode<'static, Query, EmptyMutation<Context>, EmptySubscription<Context>>;

pub fn create_schema() -> Schema {
    Schema::new(Query, EmptyMutation::new(), EmptySubscription::new())
}

EOT
```

### React Client

`npm init`

`npx gts init`

`npm install react react-dom react-router-dom`

```
npm install --save-dev @types/jest @types/react @types/react-dom @types/react-router-dom autoprefixer css-loader cssnano file-loader jest mini-css-extract-plugin postcss postcss-import postcss-loader source-map-loader style-loader tailwindcss ts-jest ts-loader webpack webpack-cli webpack-dev-server webpack-merge fork-ts-checker-webpack-plugin
```

`npx ts-jest config:init`

Setup the package.json scripts

```
"build": "webpack --config webpack.prod.js",
"start:dev": "webpack serve --config webpack.dev.js",
"test": "npx jest",
```

```
cat <<EOT > tailwind.config.js
module.exports = {
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {
      colors: {
        light: {
          shade: '#EAEDE5',
          accent: '#D3A86D',
        },
        brand: '#EEA191',
        dark: {
          shade: '#7D4F5E',
          accent: '#B16661',
        },
      },
    },
  },
  variants: {
    extend: {},
  },
  plugins: [],
  purge: ['./src/**/*.ts'],
};
EOT
```

```
cat <<EOT > webpack.common.js
const path = require('path');

module.exports = {
  entry: {
    app: './client/src/index.tsx',
  },
  plugins: [],
  resolve: {
    extensions: ['.ts', '.tsx', '.js', '.jsx'],
    alias: {
      '~': path.join(__dirname, 'src'),
    },
  },
  output: {
    publicPath: '/',
  },
};
EOT
```

```
cat <<EOT > webpack.dev.js
const {merge} = require('webpack-merge');
const common = require('./webpack.common.js');
const ForkTsCheckerWebpackPlugin = require('fork-ts-checker-webpack-plugin');

module.exports = merge(common, {
  mode: 'development',
  // Enable sourcemaps for debugging webpack's output.
  devtool: 'source-map',

  devServer: {
    port: 8080,
    historyApiFallback: true,
  },

  module: {
    rules: [
      // All files with a '.ts' or '.tsx' extension will be handled by 'ts-loader'.
      {
        test: /\.tsx?$/,
        loader: 'ts-loader',
        options: {
          transpileOnly: true,
          experimentalWatchApi: true,
        },
      },

      // All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.
      {test: /\.js$/, loader: 'source-map-loader'},

      {
        test: /\.css$/,
        use: [
          'style-loader',
          {
            loader: 'css-loader',
            options: {
              importLoaders: 1,
            },
          },
          'postcss-loader',
        ],
      },

      // File loader
      {
        test: /\.(png|jpe?g|gif|webp)$/i,
        use: [
          {
            loader: 'file-loader',
          },
        ],
      },
    ],
  },
});

EOT
```

```
cat <<EOT > webpack.prod.js
const path = require('path');
const common = require('./webpack.common.js');
const webpack = require('webpack');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const {merge} = require('webpack-merge');

module.exports = merge(common, {
  mode: 'production',

  module: {
    rules: [
      // All files with a '.ts' or '.tsx' extension will be handled by 'ts-loader'.
      {
        test: /\.tsx?$/,
        loader: 'ts-loader',
        options: {
          transpileOnly: true,
          experimentalWatchApi: true,
        },
      },

      // All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.
      {test: /\.js$/, loader: 'source-map-loader'},

      {
        test: /\.css$/,
        use: [
          MiniCssExtractPlugin.loader,
          {
            loader: 'css-loader',
            options: {
              importLoaders: 1,
            },
          },
          'postcss-loader',
        ],
      },

      // File loader
      {
        test: /\.(png|jpe?g|gif|webp)$/i,
        use: [
          {
            loader: 'file-loader',
          },
        ],
      },
    ],
  },

  plugins: [
    new MiniCssExtractPlugin({
      filename: '[name].[hash].css',
      chunkFilename: '[id].[hash].css',
    }),
    new webpack.ids.HashedModuleIdsPlugin(),
  ],

  optimization: {
    runtimeChunk: 'single',
    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\/]node_modules[\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
  },

  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
  },
});

EOT
```

```
cat <<EOT > postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
    cssnano: {
      preset: 'default',
    },
  },
};
EOT
```

`mkdir -p client/src client/test`

```
cat <<EOT > client/src/app.css
@import 'tailwindcss/base';
@import 'tailwindcss/components';
@import 'tailwindcss/utilities';

EOT
```

```
cat <<EOT > client/src/index.tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom';
import {BrowserRouter as Router, Switch, Route} from 'react-router-dom';

import './app.css';

const App = () => {
  return (
    <Router>
      <Switch>
        <Route path="/">
          <div></div>
        </Route>
      </Switch>
    </Router>
  );
};

// ReactDOM.render(
//   <App />,
//   document.body.appendChild(document.createElement(''))
// );

EOT
```

### Procfile

```
cat <<EOT >> Procfile.dev
server: cargo watch -x run
client: npm run start:dev
EOT
```

