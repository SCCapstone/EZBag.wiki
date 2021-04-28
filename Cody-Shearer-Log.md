### Apr. 19, 2021 - Apr. 26, 2021
- [fixed docker networking for cypress](https://github.com/SCCapstone/EZBag/commit/44ec69da5a34f4b41e50ba7bd2eacddf7fc146d3)
- [Fixed #196 and #187](https://github.com/SCCapstone/EZBag/commit/5ea1b1187f623dea4d6e3714e5797c05f3ee60ae) (added form input rules)
- Dozens of aesthetic improvements, mostly related to the navigation bars and how views interact with them
- Fixed our poor implementation of the [default application markup](https://vuetifyjs.com/en/components/application/#default-application-markup), allowing me to [decouple navigation bars from the views](https://github.com/SCCapstone/EZBag/commit/52654df9f35f677e6d7acceb23ef84f68d175357) (i.e. navigation bars are now siblings of views, rather than parents).
- [Made splash page for website milestone](https://github.com/SCCapstone/EZBag/commit/650419648bb46fce90f50a408672db59e195880b)
- [Spruced up registration page, fixed #181 and fixed #182](https://github.com/SCCapstone/EZBag/commit/b1436fdd6b9c167e81110fdfc1a10007ad1ba3b1)
- [Spruced up the login page and fixed #185](https://github.com/SCCapstone/EZBag/commit/ec8fd065a5b0b6d5e579d1b36b85dc889b420b1f)

### Apr. 11, 2021 - Apr. 18, 2021
- [Migrated cypress to a docker container](https://github.com/SCCapstone/EZBag/commit/0e43609d47e2758e84f49a71d9da92dfc69444cb)
- Found and reported bugs for DecisionGame

### Apr. 4, 2021 - Apr. 10, 2021
- Got cypress tests working with docker
- Testing DecisionGame project for QA

### Mar. 27, 2021 - Apr. 3, 2021
- [fixed cart requests continuing after logout](https://github.com/SCCapstone/EZBag/issues/152)
- [docker-ized the whole project](https://github.com/SCCapstone/EZBag/commit/536004713299bdefa8deb1aba9dea466c6b29ee1) 

### Mar. 19, 2021 - Mar. 26, 2021
- stashed changes for docker-izing app to recover/fix changes in [these](https://github.com/SCCapstone/EZBag/commit/fca537ec71094602da9ec8754cf329c2936c6059) bad [commits](https://github.com/SCCapstone/EZBag/commit/5f54b956edccb698d1279734abfaaebd15668e47)
- stashed changes for cypress testing to work on [docker-izing app](https://github.com/SCCapstone/EZBag/issues/150)
- began writing [cypress tests](https://github.com/SCCapstone/EZBag/issues/145)

### Mar. 11, 2021 - Mar. 18, 2021
- [fixed lack of camera permissions preventing product card from opening](https://github.com/SCCapstone/EZBag/issues/119)
### Mar. 3, 2021 - Mar. 10, 2021
- [fixed merchant login route](https://github.com/SCCapstone/EZBag/issues/125)
- [Investigated alternatives for scandit](https://github.com/SCCapstone/EZBag/issues/126)
- [Restructured front-end routing to avoid businessID redirect and hacky navbar](https://github.com/SCCapstone/EZBag/issues/115)

### Feb. 23, 2021 - Mar. 2, 2021
- fixed several long standing bugs related to duplicate scandit instances

### Feb. 15, 2021 - Feb. 22, 2021
- [added merchant views to frontend](https://github.com/SCCapstone/EZBag/issues/106) while reorganizing frontend folder
- [fixed "cart is empty" bug](https://github.com/SCCapstone/EZBag/issues/103), where I was misusing 'context' in vuex actions
- [entirely refactored](https://github.com/SCCapstone/EZBag/issues/96) vuex module (and all files using vuex): 

### Feb. 7, 2021 - Feb. 14, 2021
- researched vuex-persist filters as alternative to implementing second vuex module for storing previously queried products
- helped BrendanR find a suitable component for popups

### Jan. 29, 2021 - Feb. 05, 2021
- moved usertoken from local storage to a secure key
- completely reorganized and reformatted project readme

### Jan. 21, 2021 - Jan. 28, 2021
- [enabled re-scanning of barcodes, removed laser and mirror effect, and fixed duplicate scans](https://github.com/SCCapstone/EZBag/commit/505ecabff740f2ebfed2e4bbfbd65a57dd3cbb1a)
- added more explanation and better formatting for testing section of readme
- added behavioral testing for the customer frontend using cypress

### Jan. 13, 2021 - Jan. 20, 2021
- moved wiki images to wiki repo: https://github.com/SCCapstone/EZBag.wiki.git
- removed stale branches
- removed old folders in Frontend
- updated issues to reflect expectations for beta release

## [Personal Research Repo](https://github.com/SCCapstone/m3-CJShearer/)

* SPA with tic-tac-toe using Vue and [Vue Material Design](https://vuematerial.io/).
### Nov. 23, 2020 - Nov. 30, 2020
- added display of cart total (subtotal and tax) to cart view
- added methods for capturing tax associated with cart

### Nov. 15, 2020 - Nov. 22, 2020
- Separated product component from cart for re-usability in other views 
- Added product quantity related functions to checkout view
- Added TODOs for future work in checkout view and cart store module
- Refactored and added some functions to the cart store module 

### Nov. 8, 2020 - Nov. 14, 2020
- ["Vue-router-ified"](https://github.com/SCCapstone/EZBag/commit/f97a5ad940498f5467f67759c37d4ca25b0e45a2) the demo to make it support multiple pages.
- Added [state management for product quantity in cart](https://github.com/SCCapstone/EZBag/commit/754c728d579d33b372dc24e2d7174a44808d8d4f). 
- Made simple demo for generating list of items given cart using vuex (state management) and vuetify (material components).

### Nov. 1, 2020 - Nov. 7, 2020
- Began [work](https://github.com/SCCapstone/EZBag/issues/29) on cart checkout view.
- Finished setting up back-end and got Blake's tests imported into postman.

### Oct. 24, 2020 - Oct. 31, 2020
- Wrote [Ethical Issues wiki](https://github.com/SCCapstone/EZBag/wiki/Ethical-Issues)

### Oct 16, 2020 - Oct. 23, 2020
- Merged changes and resolved merge-conflicts for source-control milestone
- Helped Blake and Will create readme for source-control milestone
- Added/formatted wiki page for database schema.
- Added and modified some collections in database schema for architecture milestone. 

### Oct 8, 2020 - Oct 15, 2020
- Wrote SPA explanation for architecture milestone and added wiki page.
- Built and submitted final research project.

### Sep 30, 2020 - Oct 7, 2020
* Reformatted requirements wiki and and embedded images of views. 
* Added in-progress frameworks and technologies (vanilla node.js, vue, and vuex) to research project repo as branches (only master will have the final project).
* Followed tutorials for [vue js](https://www.youtube.com/watch?v=Wy9q22isx3U) and [vuex](https://www.youtube.com/watch?v=5lVQgZzLMHc).
* Began implementing material design components for research project.
* Implemented basic javascript tic-tac-toe game for research project.
* Squashed some bugs in development environment for research project.

### Sep 22, 2020 - Sep 29, 2020
* Built initial environment for personal research repo
* Researched webpack and webpack modules to understand how to build dev and build environment.
* Added requirements for cart checkout view and linked wiki issues
* Created list of requirements for cart checkout view

### Sep 14, 2020 - Sep 21, 2020
* Reviewed and altered color scheme and UI choices with Blake
* Finished [MDC-101 Web Tutorial](https://codelabs.developers.google.com/codelabs/mdc-101-web/)
* Updated image formatting on ["design" wiki page](https://github.com/SCCapstone/EZBag/wiki/Design). See [this gist comment](https://gist.github.com/DavidWells/7d2e0e1bc78f4ac59a123ddf8b74932d#gistcomment-3456611) for details on clearing image alignment.
* Created description of cart checkout view on design wiki page.
* Researched systems of guidelines for UI. Settled on [Material Design Components for Web](https://material.io/develop/web) and updated project description wiki to reflect this.
* Began making primitive view for shopping cart

### Sep 7, 2020 - Sep 13, 2020
* Reviewed and provided feedback for Blake's figma design
* Closed #11
* Created and pushed branch for future front-end design

### Aug 28, 2020 - Sep 6, 2020
* Started personal log. 
* Added Milestones to repo. 
* Made wiki pages for "Project Description" and "Team Organization". 
* Tested development environment by building our test webapp and deploying with tomcat.
* Investigated use of [XMLHttpRequest, fetch, Axios, and jQuery for making api calls](https://levelup.gitconnected.com/all-possible-ways-of-making-an-api-call-in-plain-javascript-c0dee3c11b8b). Decided to use [Axios](https://github.com/axios/axios).
* Researched small-business - their business structure, profit margins, target demographic, etc.
* Identified a stakeholder in our app (business owner), along with their goals, expectations and problems.
* Wrote and added persona to wiki for a store owner - Dillan Hodge.
* Created custom sidebar for wiki