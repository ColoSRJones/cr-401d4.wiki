# React Testing and Deployment

## [static rendering - enzyme](https://airbnb.io/enzyme/docs/api/render.html)

Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure.

render returns a wrapper very similar to the other renderers in enzyme, mount and shallow; however, render uses a third party HTML parsing and traversal library Cheerio. We believe that Cheerio handles parsing and traversing HTML extremely well, and duplicating this functionality ourselves would be a disservice.

## [shallow mounting - enzyme](https://airbnb.io/enzyme/docs/api/shallow.html)

Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.

As of Enzyme v3, the shallow API does call React lifecycle methods such as componentDidMount and componentDidUpdate. You can read more about this in the version 3 migration guide.

## [full mounting - enzyme](https://airbnb.io/enzyme/docs/api/mount.html)

Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.

Full DOM rendering requires that a full DOM API be available at the global scope. This means that it must be run in an environment that at least “looks like” a browser environment. If you do not want to run your tests inside of a browser, the recommended approach to using mount is to depend on a library called jsdom which is essentially a headless browser implemented completely in JS.

Note: unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM. Keep that in mind while writing your tests and, if necessary, use .unmount() or something similar as cleanup.

## [snapshot testing](https://jestjs.io/docs/en/snapshot-testing)

Snapshot Testing with Jest
A similar approach can be taken when it comes to testing your React components. Instead of rendering the graphical UI, which would require building the entire app, you can use a test renderer to quickly generate a serializable value for your React tree.

## [deploying react apps to aws cloudfront](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)

## [ci in react/aws](https://medium.com/@kyle.galbraith/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)

## [selenium](https://www.seleniumhq.org/)

## [web driver](https://webdriver.io/)

## [nightmare](http://www.nightmarejs.org/)

# Bookmark

## [styleguidist](https://react-styleguidist.js.org/docs/getting-started.html)

## [enzyme](https://airbnb.io/enzyme/docs/api/)

## [nightmare](http://www.nightmarejs.org/)

## [AWS](https://aws.amazon.com/)

