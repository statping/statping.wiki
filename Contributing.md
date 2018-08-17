Have a feature you want to implement into Statup!? Awesome! Follow this guide to see how you can test, compile and build Statup for production use. I recommend you use `make` with this process, it will save you time and it will auto include many customized parameters to get everything working correctly.

# Dependencies
Statup has a couple of required dependencies when testing and compiling the binary. The [Makefile](https://github.com/hunterlong/statup/blob/master/Makefile) will make these tasks a lot easier. Take a look at the Makefile to see what commands are ran. Run the command below to get setup right away.
```bash
make dev-deps
```
List of requirements for compiling assets, building binary, and testing.
- [Go Language](https://golang.org/) (currently `1.10.3`)
- [Docker](https://docs.docker.com/)
- [SASS](https://sass-lang.com/install)
- [Cypress](https://www.cypress.io/) (only used for UI testing, `make cypress-install`)

# Compiling Assets
This Golang project uses [rice](https://github.com/GeertJohan/go.rice) to compile static assets into a single file. The file `source/rice-box.go` is never committed to the Github repo, it is automatically created on build. Statup also requires `sass` to be installed on your local OS. To compile all the static assets run the command below:

```bash
make compile
```
After this is complete, you'll notice the `source/rice-box.go` file has been generated. You can now continue to build, and test.

# Testing
Statup includes multiple ways to Test the application, you can run the `make` command, or the normal `go test` command. To see the full experience of your updates, you can even run Cypress tests which is in the `.dev/test` folder.

Statup will run all tests in `cmd` folder on MySQL, Postgres, and SQLite databases. You can run `make databases` to automatically create MySQL and Postgres with Docker.

###### Go Unit Testing:
```bash
make test
```

###### Cypress UI Testing:
```bash
make cypress-test
```

###### Test Everything:
```bash
make test-all
```

# Build
Statup will build on all operating systems except Windows 32-bit. I personally use [xgo](https://github.com/karalabe/xgo) to cross-compile on multiple systems using Docker. Follow the commands below to build on your local system.

###### Build for local operating system:
```bash
make build
```

# Compile for Production
Once you've tested and built locally, you can compile Statup for all available operating systems using the command below. This command will require you to have Docker.

```bash
make build-all
```

# What Now
Everything tested, compiled and worked out!? Awesome! 💃 You can now commit your changes, and submit a Pull Request with the features/bugs you added or removed.

# Makefile Commands
```bash
make build                         # build the binary
make install
make run
make test
make coverage
make docs
# Building Statup
make build-all
make build-alpine
make docker
make docker-run
make docker-dev
make docker-run-dev
make databases
make dep
make dev-deps
make clean
make compress
make cypress-install
make cypress-test
```



