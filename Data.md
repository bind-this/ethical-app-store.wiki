## Fake data:
* [Faker](https://github.com/stympy/faker)

## Potential source of actual data:
* [fnd.io](https://fnd.io/#/us/charts/iphone/top-free/all)
* [AppDb](http://appdb.store/)

## Data scrapers:
* webscraper.io
* Puppeteer
* Chrome Headless
* Nightmare.js

## Temporary sitemap
`{"startUrl":"https://fnd.io/#/us/charts/iphone/top-free/all","selectors":[{"parentSelectors":["_root"],"type":"SelectorLink","multiple":false,"id":"link","selector":"a.pull-left","delay":""},{"parentSelectors":["link"],"type":"SelectorText","multiple":false,"id":"name","selector":"h1.page-title span","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorImage","multiple":false,"id":"icon","selector":"div.ii-icon-wrapper img.ii-icon","downloadImage":false,"delay":""},{"parentSelectors":["link"],"type":"SelectorText","multiple":false,"id":"author","selector":"span.ember-view a.ember-view","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorText","multiple":false,"id":"price","selector":"span.ember-view a.btn","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorText","multiple":false,"id":"category","selector":"div.ii-metadata1-row:nth-of-type(2)","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorText","multiple":false,"id":"version","selector":"div.text-muted div.col-xs-12 div","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorImage","multiple":true,"id":"images","selector":"img.ember-view","downloadImage":false,"delay":""},{"parentSelectors":["link"],"type":"SelectorText","multiple":false,"id":"description","selector":"div.preformatted-text","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorElementClick","multiple":true,"id":"clickreview","selector":"p.ii-review-content","clickElementSelector":"a.btn:nth-of-type(2)","clickElementUniquenessType":"uniqueText","clickType":"clickOnce","discardInitialElements":false,"delay":"500"},{"parentSelectors":["clickreview"],"type":"SelectorText","multiple":true,"id":"review","selector":"_parent_","regex":"","delay":""},{"parentSelectors":["link"],"type":"SelectorElementClick","multiple":false,"id":"next","selector":"div.app-main","clickElementSelector":"div.subnav-right a.btn:nth-of-type(2)","clickElementUniquenessType":"uniqueText","clickType":"clickOnce","discardInitialElements":true,"delay":""}],"_id":"fnd"}`