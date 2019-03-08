```js
module.exports = {
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'WIP',
        'build',
        'chore',
        'ci',
        'docs',
        'feat',
        'fix',
        'perf',
        'refactor',
        'revert',
        'style',
        'test'
      ]
    ]
  },
  extends: [
    '@commitlint/config-lerna-scopes',
    '@commitlint/config-conventional'
  ]
}
```