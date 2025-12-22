To add a page, you'll need to : 

- Create a file <name>.html in `src/pages`
- Add it to the `vite.config.ts` file under `build.rollupOptions.input`
- Create a folder <name> in `src/pages` with a file `main.ts` and `App.vue`. 

The `main.ts` file will contain exactly this : 
```js
import {i18n} from '@/lang/importLangs'
import { createApp } from 'vue'
import App from './App.vue'

let app = createApp(App)

app.use(i18n)
app.mount('#app')
```

The App.vue will contain the content of the page. 