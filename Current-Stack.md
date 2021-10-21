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
cat <<EOT >> Rocket.toml
[default]
template_dir = "templates"

[global.databases]
pg = { url = "" }

EOT
```

### Diesel

```
cat <<EOT >> .env
DATABASE_URL=postgres://localhost/$SCAFFOLD_PROJECT
ROCKET_DATABASES='{pg={url="postgres://localhost/$SCAFFOLD_PROJECT"}}'
EOT
```

`diesel setup`

### Rocket

```
cat <<EOT >> db.rs
use rocket_sync_db_pools::{database, diesel};

#[database("pg")]
pub struct Conn(diesel::PgConnection);

EOT
```

```
cat <<EOT >> main.rs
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
        routes::pages::index,
        graphql::routes::graphiql,
        graphql::routes::get_graphql_handler,
        graphql::routes::post_graphql_handler
      ],
    )
}

EOT
```

```
cat <<EOT >> routes.rs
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
cat <<EOT >> middleware/mod.rs
use rocket_dyn_templates::tera::{from_value, to_value, Error, Result, Value};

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
cat <<EOT >> graphql/mod.rs
pub mod routes;
pub mod schema;

EOT
```

```
cat <<EOT >> graphql/routes.rs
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
cat <<EOT >> graphql/schema.rs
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

### Procfile

```
cat <<EOT >> Procfile.dev
server: cargo watch -x run
client: npm run start:dev
EOT
```

