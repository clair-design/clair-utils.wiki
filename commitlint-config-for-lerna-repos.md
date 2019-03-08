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

```sh
yarn add --dev @commitlint/cli \
  @commitlint/config-conventional \
  @commitlint/config-lerna-scopes \
  commitizen \
  cz-lerna-changelog
```

- https://yarnpkg.com/blog/2017/08/02/introducing-workspaces/