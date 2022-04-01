## Using both Express and Mirage

### About

There are two different common ways to mock API calls when developing locally with Ember: Mirage and Express.
To me `ember-cli-mirage` is THE way to easily develop complex fixtures and testing scenarios that can be used in both manual tests and acceptance tests. In the other hand, I rarely use Express.
This note is about the reasons why we sometimes need both and how to set up Express.

### Mirage limit
Mirage answers a lot of use cases regarding API calls. But it has a limit: it can intercept only ajax and fetch calls. This limit is not often raised, but we can meet it. 

For instance, let's imagine a document preview page. When visiting the page, an image file is returned by the backend. Now, the issue here is the call that gets this image is not an ajax or fetch call. The preview is built by generating in the DOM an image element with a source set dynamically, and the browser natively goes to find this source, without using ajax or fetch. 

```hbs
<img src={{this.fileURL}} class="preview-image" alt={{this.filename}}>
```

So in other words: the API call to get the image is not caught by Mirage, and without any other mock solution but Mirage, there is no testing image that can be fetched and the preview cannot be tested manually. 

### Express as a second net
At the contrary of Mirage that mocks API calls by "acting like" a server, an Express server is an actual local server that runs locally. So the way calls are performed as no importance here, you can mock everything with Express, including the image preview. 

Once again, Ember does everything for you  🐹❤️ 

Ember framework allows you to run an express server almost magically. All you need to do is: 

```
ember g http-mock your-mock
```

And there you have your server folder with an Express server and your "your-mock" resource to configure. From this point, Express js documentation will be your main reference to achieve what you have in mind.

Each time you will run `ember s`, Ember will run both the frontend and the Express server, there is no additional action to use the Express server locally.

Something like this:
```
// server/mocks/your-mock.js

module.exports = function(app) {
  const express = require('express')
  let previewRouter = express.Router()

  previewRouter.get('/:id/preview.png', function(req, res) {
    res.sendFile('my-mock-image.png', {
      root: __dirname
    })
  })

  app.use('/api/someroute/preview', previewRouter)
}
```
(With `my-mock-image.png` in the same folder and `/:id/preview.png` the expected URL for preview)


## Preventing test failure on exception

```js
  /*
   * onUncaughtException override can be a workaround to manage a use case where an unhandled exception is the expected behaviour
   * - https://github.com/emberjs/ember-qunit/issues/592
   * - https://github.com/snewcomer/ember-stateful-promise/blob/f151a254f1ad7a060e474abd551e686e83723b8f/tests/integration/components/playground-test.js
   */
  let tmp
  hooks.before(() => {
    tmp = QUnit.onUncaughtException
    QUnit.onUncaughtException = () => {}
  })

  hooks.after(() => {
    QUnit.onUncaughtException = tmp
  })
```
