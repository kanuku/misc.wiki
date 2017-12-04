### Building a react app from scratch
1. Break the app into components
2. Build a static version of the app
3. Determine what should be stateful
4. Determine in which component each piece of state should live 
5. Hard-code initial states
6. Add inverse data flow
7. Add server communication

---
#### Start new project
```

  npm start
#    Starts the development server.

  npm run build
#    Bundles the app into static files for production.

  npm test
#    Starts the test runner.

  npm run eject
#    Removes this tool and copies build dependencies, configuration files
#    and scripts into the app directory. If you do this, you can’t go back!
```

---
#### Add semantic ui
 * See [demo](http://semantic-ui-forest.com/themes/)
 * How to [customize](http://learnsemantic.com/developing/customizing.html#introduction)  
 * Known [issue](https://github.com/Semantic-Org/Semantic-UI/issues/2971)
```sh
# 1. in the root of your project
npm install semantic-ui

# 2. choose instal location: `public/semantic-ui`

# 3. Select your theme and configure other variables here: `semantic-ui/src/site/globals/site.variables`

# 4. After completion navigate to public/semantic-ui and run "gulp build" to build
cd public/semantic-ui
gulp build

```