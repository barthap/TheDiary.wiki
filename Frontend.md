# TheDiary Frontend


***

Frontend dependencies:

- [ReactJS]
- [React Router v4]
- [Redux]
- [TypeScript]
- [Babel] - JS compiler, _some of the code isn't written in TypeScript_
- [Webpack]
- [ExpressJS] - Server for SSR


# Installation

Node Version: `v9.0.0^`

Clone repository, cd into `Frontend` directory, then:

    npm install

or, if you are using `yarn`:

    yarn install

# Configuration
There is some configuration worth mentioning. There is a `webpack` directory, containing all
Webpack configuration files:
- `client.dev.js` - for Development build
- `client.prod.js` - for production build without SSR
- `client.ssr.prod.js` - for SSR, build of client-side
- `server.prod.js` - for SSR, build of server
In each of this file, at the bottom in plugins section, where `webpack.DefinePlugin` is configured,
there are some important constants:
- `BASE_URL` - if your client URL will be `http://example.com/diary/client`, set it to `/diary/client`.
This is needed for React-router to work properly
- `API_URL` - the URL, where backend server can be accessed


Also, there's a `client/.htaccess` file needed for the app to work properly on Apache servers. In the last line
you also have to set proper URI for the client, as mentioned in `BASE_URL` description.
This is needed for React-router to work properly

You can also look at HTML template:
- `client/index.html` for client-side prod
- `server/views/...` for development and SSR

# How to run
> You need to run [Backend server](https://github.com/barthap/TheDiary/wiki/Backend) first if you want your
frontend to work properly

## Developing App with [Hot Reload]
To develop your own react application, you can take advantage of React Hot Loader and Webpack Dev Server. To develop app with hot reload:

    npm run dev

Now you can access your react application on http://localhost:3000

## Production build and Deploy
### Client-side render
To make a production build, run the following command:
```
npm prod
```
or 
```
yarn prod
```
Webpack will then build the app and all files in `dist` folder. You can now copy then
into your server (for example Apache).

***

### Server side render
> _**NOTE**:_ SSR is considered as being deprecated, because the app does not need to be SEO friendly

> Currently, SSR may not work properly, official SSR support is suspended

To make a production build with SSR, run the following commands

    npm run build
  
This will create create two files: `index.js` in `server/public/js` and `server.js` in `server/bin`.

`server.js` will be used for serving the application on port 3000 and `index.js` is the actual Frontend app itself.

Finally run

    npm start

The you will be able to access Frontend from http://localhost:3000.

To get a distributable tarball of your application, run this command

    npm pack

Remember that you have to run `npm run build` before doing this. This will create a tar.gz file in your root folder. The contents in this file is deployable. All you need to do is copy the contents inside package folder inside this tar.gz file to your server and run the app with something like [pm2].


[ReactJS]: <https://facebook.github.io/react/>
[Babel]: <https://babeljs.io/>
[Webpack]: <https://webpack.github.io/>
[React Router v4]: <https://reacttraining.com/react-router/>
[Hot Reload]: <https://stackoverflow.com/questions/41428954>
[ExpressJS]: <http://expressjs.com/>
[Redux]: <http://redux.js.org/>
[pm2]: <https://github.com/Unitech/pm2>
[TypeScript]: <https://www.typescriptlang.org/>
