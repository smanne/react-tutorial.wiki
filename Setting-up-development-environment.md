In this page, I cover setting up a development environment, this page is totally focused on mac OS.

For Linux also more or less same instructions will apply, I will try to cover Linux environment where ever possible.

## Installing node
The first thing we need to do, when we are starting React js development is installing Nodejs. There are multiple ways to install node js in mac. I prefer using [Homebrew](http://brew.sh/)<sup>1</sup> as it is the easiest way to install & also to uninstall 😄.

#### Using Homebrew method [(?)](https://en.wikipedia.org/wiki/Homebrew_(package_management_software))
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

##### References

1. [What is Homebrew](https://en.wikipedia.org/wiki/Homebrew_(package_management_software))