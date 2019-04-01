## Running the Project Locally
To run this project in your local machine for development and testing purposes, see the [Installing](#installing) section.

These instructions will get you a copy of the project up and running on your local machine.

### Prerequisites

Make sure, you have `node` and `npm` installed in your development environment, with `node -v` and `npm -v`.

### Installing

Clone the repository;

Over HTTPS:

```
git clone https://github.com/avalonmediasystem/structured-metadata-editor-react.git
```

OR,
Over SSH:

```
git clone git@github.com:avalonmediasystem/structured-metadata-editor-react.git
```

Install dependencies;

```
cd structured-metadata-editor

yarn install
```

Run the application;

```
yarn start
```

This will start a development server in your `http://localhost:3123`, by default it will pull a publicly available sample master file from a staging server at Indiana University, www.spruce.dlib.indiana.edu. If you want to use your own data, please see the [[ Developer Guide | developer-guide#using-your-own-data ]].

### Testing
This application has test suites written some of the React components using [Enzyme](https://airbnb.io/enzyme/) and most of the logic at this point of time, and these tests are integrated with [Jest framework](https://jestjs.io/). To run all the test suites, run;

```
yarn test
```

### Deploying

This application is deployed using GitHub pages, which is set-up in the [`package.json`](https://github.com/avalonmediasystem/structured-metadata-editor-react/blob/master/package.json#L5). To deploy, 
switch to `master` branch on your local machine, and make sure everything is up-to-date and then run,
```
yarn deploy
```

## See a Demo

A sample of the application is hosted [here](https://avalonmediasystem.github.io/structured-metadata-editor-react/), with GitHub pages.
