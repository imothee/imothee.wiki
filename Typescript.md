# Typescript

## Bootstrap

`npm init`
`npx gts init`

`npm install react react-dom react-router-dom`

`npm install --save-dev @types/jest @types/react @types/react-dom @types/react-router-dom autoprefixer css-loader cssnano file-loader jest mini-css-extract-plugin postcss  postcss-import postcss-loader source-map-loader style-loader tailwindcss ts-jest ts-loader webpack webpack-cli webpack-dev-server webpack-merge`

`npx ts-jest config:init`

`   "build": "webpack --config webpack.prod.js",`
    `"start": "webpack serve --config webpack.dev.js",`
    `"test": "npx jest",`

`cat > postcss.config << EOF`
`module.exports = {`
  `plugins: {`
    `tailwindcss: {},`
    `autoprefixer: {},`
    `cssnano: {`
      `preset: 'default',`
    `},`
  `},`
`};`
`EOF`

`cat > tailwind.config.js << EOF`
`module.exports = {`
  `darkMode: false, // or 'media' or 'class'`
  `theme: {`
    `extend: {`
      `colors: {`
        `light: '#F8F8F6',`
        `'light-accent': '#8C9495',`
        `brand: '#A8ABB2',`
        `'dark-accent': '#8C8B96',`
        `dark: '#354B52',`
        `'dark-secondary': '#232e31',`
      `},`
    `},`
  `},`
  `variants: {`
    `extend: {},`
  `},`
  `plugins: [],`
  `purge: ['./src/**/*.ts'],`
`};`
`EOF`

`cat > webpack.common.js << EOF`
`const path = require('path');`
`const HtmlWebpackPlugin = require('html-webpack-plugin');`

`module.exports = {`
  `entry: {`
    `app: './src/index.tsx',`
  `},`
  `plugins: [`
    `new HtmlWebpackPlugin({`
      `title: 'Output Management',`
    `}),`
  `],`
  `resolve: {`
    `extensions: ['.ts', '.tsx', '.js', '.jsx'],`
    `alias: {`
      `'~': path.join(__dirname, 'src'),`
    `},`
  `},`
  `output: {`
    `publicPath: '/',`
  `},`
`};`
`EOF`

`cat > webpack.dev.js << EOF`
`const {merge} = require('webpack-merge');`
`const common = require('./webpack.common.js');`

`module.exports = merge(common, {`
  `mode: 'development',`
  `// Enable sourcemaps for debugging webpack's output.`
  `devtool: 'source-map',`

  `devServer: {`
    `port: 8080,`
    `historyApiFallback: true,`
  `},`

  `module: {`
    `rules: [`
      `// All files with a '.ts' or '.tsx' extension will be handled by 'ts-loader'.`
      `{`
        `test: /\.tsx?$/,`
        `loader: 'ts-loader',`
        `options: {`
          `transpileOnly: true,`
          `experimentalWatchApi: true,`
        `},`
      `},`

      `// All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.`
      `{test: /\.js$/, loader: 'source-map-loader'},`

      `{`
        `test: /\.css$/,`
        `use: [`
          `'style-loader',`
          `{`
            `loader: 'css-loader',`
            `options: {`
              `importLoaders: 1,`
            `},`
          `},`
          `'postcss-loader',`
        `],`
      `},`

      `// File loader`
      `{`
        `test: /\.(png|jpe?g|gif|webp)$/i,`
        `use: [`
          `{`
            `loader: 'file-loader',`
          `},`
        `],`
      `},`
    `],`
  `},`
`});`
`EOF`

`cat > webpack.prod.js << EOF`
`const path = require('path');`
`const common = require('./webpack.common.js');`
`const webpack = require('webpack');`
`const MiniCssExtractPlugin = require('mini-css-extract-plugin');`
`const {merge} = require('webpack-merge');`

`module.exports = merge(common, {`
  `mode: 'production',`

  `module: {`
    `rules: [`
      `// All files with a '.ts' or '.tsx' extension will be handled by 'ts-loader'.`
      `{`
        `test: /\.tsx?$/,`
        `loader: 'ts-loader',`
        `options: {`
          `transpileOnly: true,`
          `experimentalWatchApi: true,`
        `},`
      `},`

      `// All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.`
      `{test: /\.js$/, loader: 'source-map-loader'},`

      `{`
        `test: /\.css$/,`
        `use: [`
          `MiniCssExtractPlugin.loader,`
          `{`
            `loader: 'css-loader',`
            `options: {`
              `importLoaders: 1,`
            `},`
          `},`
          `'postcss-loader',`
        `],`
      `},`

      `// File loader`
      `{`
        `test: /\.(png|jpe?g|gif|webp)$/i,`
        `use: [`
          `{`
            `loader: 'file-loader',`
          `},`
        `],`
      `},`
    `],`
  `},`

  `plugins: [`
    `new MiniCssExtractPlugin({`
      `filename: '[name].[hash].css',`
      `chunkFilename: '[id].[hash].css',`
    `}),`
    `new webpack.ids.HashedModuleIdsPlugin(),`
  `],`

  `optimization: {`
    `runtimeChunk: 'single',`
    `splitChunks: {`
      `cacheGroups: {`
        `vendor: {`
          `test: /[\\/]node_modules[\\/]/,`
          `name: 'vendors',`
          `chunks: 'all',`
        `},`
      `},`
    `},`
  `},`

  `output: {`
    `filename: '[name].[contenthash].js',`
    `path: path.resolve(__dirname, 'dist'),`
  `},`
`});`
`EOF`