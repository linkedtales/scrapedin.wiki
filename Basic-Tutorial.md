### Requirements

- Node.js >= 7.6.0: You can download Node.js [here](https://nodejs.org/en/).

### Instalation
- via [npm](https://www.npmjs.com/package/scrapedin): `npm i scrapedin`

### Usage:

1. Require scrapedin in your code:
    ```javascript
    const scrapedin = require('scrapedin')
    ```

2. Create an `options` object with `scrapedin` parameters:
    ```javascript
    const options = {
      email: 'your.linkedin@email.com',
      password: 'your.linkedin.password'
    }
    ```

See all options [here](https://github.com/linkedtales/scrapedin/wiki/Documentation#--options-object), you can also [login via cookies](https://github.com/linkedtales/scrapedin/wiki/Using-Cookies-To-Login).

3. Call `scrapedin` function, and use the returned `profileScraper` function to scrap a LinkedIn profile:

    ```javascript
    const profileScraper = await scrapedin(options)
    const profile = await profileScraper('https://www.linkedin.com/in/some-profile/')
    ```

Same code above using `Promise` instead `async`/`await`:

```javascript
scrapedin(options)
.then((profileScraper) => profileScraper('https://www.linkedin.com/in/some-profile/'))
.then((profile) => console.log(profile))
```
