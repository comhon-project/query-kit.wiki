Install `query-kit` with npm : 
```
> npm i @query-kit/vue
```
**Warning!**  
If you use `vite`, in your dev environnement, you have to specify the following vite configuration (`vite.config.js`) : 
```JS
optimizeDeps: {
  exclude: ['@query-kit/vue'],
},
```

If you want to use a predined style, you must : 
* install theme package
 ```
> npm i @query-kit/themes
```

* then import theme file (should be placed in `main.js` file) :
```JS
import "@query-kit/themes/default";
```