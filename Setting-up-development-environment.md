In this page, I cover setting up a development environment, this page is totally focused on mac OS.

For Linux also more or less same instructions will apply, I will try to cover Linux environment where ever possible.

## Installing node
The first thing we need to do, when we are starting React js development is installing Nodejs. There are multiple ways to install node js in mac. I prefer using [Homebrew](http://brew.sh/)<sup>1</sup> as it is the easiest way to install & also to uninstall 😄.

#### Using Homebrew method
First, install Homebrew 
```shell
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Then run `brew update` to make sure Homebrew is up to date.

Next, install node
```shell
brew install node
```

Check node version
```shell
node --version
```

## Running Hello World 
In this section, we will write `Hello World` in node js.

Create index.js with following code.
```js
console.log('Hello World');
```
Run it using 
```shell
node index.js
```

## Node Package manager
`npm` is the package manager for Node. Along with managing packages, npm also helps you to generate `package.json`
To start a node project

1. Create an empty folder `mkdir mynodeproj`
2. Go to project folder `cd mynodeproj`
3. run `npm init`, this will ask you few questions, after that package.json file gets created.

Sample package.json
```json
{
  "name": "mynodeproj",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```

##### References

1. [What is Homebrew](https://en.wikipedia.org/wiki/Homebrew_(package_management_software))