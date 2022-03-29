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
