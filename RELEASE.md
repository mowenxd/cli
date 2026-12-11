# NPM 发布过程

## LOGIN
npm config set registry https://registry.npmjs.org/
npm login [--registry=https://registry.npmjs.org/]
npm whoami [--registry=https://registry.npmjs.org/]

## 发布之前
npm view @mowenxd/cli version  [--registry=https://registry.npmjs.org/]
npm pack --dry-run [--registry=https://registry.npmjs.org/]

## 完成发布
npm publish --access public [--registry=https://registry.npmjs.org/]

## 检测三方源同步情况

npm view @mowenxd/cli version --registry=https://registry.npmmirror.com
npm view @mowenxd/cli version --registry=https://registry.npmjs.org
