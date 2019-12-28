# Installing on Mac
Statping includes an easy to use [Homebrew Formula](https://github.com/hunterlong/homebrew-statping) to quick get your Status Page up and running locally. Statping on brew is automatically generated for each new release to master. Install with the commands below,
```bash
brew tap hunterlong/statping
brew install statping
```

<p align="center">
<img width="80%" src="https://img.cjx.io/statupbrewinstall.gif">
</p>

If you don't have brew, then you can install it with this command below:
```shell
curl -o- -L https://statping.com/install.sh | bash
```

Once you've installed it, checkout which version you have by running `statping version`.

# Compiling SCSS for Custom Theme
Statping requires `sass` to be installed to the local machine to compile SCSS into CSS if you want to use the Custom Theme features. 

- Node: `npm install sass -g`
- Ruby: `gem install sass`
