# Welcome to the react-bootstrap wiki!

These wiki pages are primarily intended to aid in documenting patterns and practices used in developing this library. User documentation can be found at http://react-bootstrap.github.io/


## 1.0.0 Roadmap

While [@stevoland](https://github.com/stevoland) and [@pieterv](https://github.com/pieterv) have done an amazing job at getting this project started, we have a lot of work to do to declare this library ready for a 1.0.0 release. As mentioned in the [Maintaining - Releases](https://github.com/react-bootstrap/react-bootstrap/blob/master/MAINTAINING.md#releases) documentation, we will do everything in our power to ensure that [semver](http://semver.org/) guidelines are followed. Currently, the question stands, when is the best time we can confidently release 1.0.0. The following guidelines should be considered to make such a declaration.

- [x] __Favicon__ - Short but important for branding, add the RB logo as favicon for docs site.

- [ ] __Consistent API__ - From component to component we should ensure that similar concepts are implemented in a clear and intuitive manner.

  - [ ] __`onClick` handlers__ - function signature `function(event, [eventKey])`
    - On anchors, we don't call `e.preventDefault()` that should be left to the consumer.

  - [x] __`onSelect` handlers__ - Ongoing conversation [#419](https://github.com/react-bootstrap/react-bootstrap/issues/419)

  - [x] Correct English on Components name *(Collapsable => Collapsible)* [#425](https://github.com/react-bootstrap/react-bootstrap/issues/425)

  - [x] Figure out either a naming scheme or another method for applying classNames for nested elements within a component. See [#560](https://github.com/react-bootstrap/react-bootstrap/issues/560) and [#517](https://github.com/react-bootstrap/react-bootstrap/issues/517)

- [x] [__styleMap__](https://github.com/react-bootstrap/react-bootstrap/blob/master/src/styleMaps.js) - [Trevor Robinson](https://github.com/trevrob) did fantastic work on improvements, but, unfortunately, it is still being used blindly by many components. One issue with this is some components are failing to apply classes. For example, a `Button` component does not currently have CSS defined for `tabs` or `pills`, which this implementation should allow. Further investigation is still needed to find a proper solution.

- [x] __Simple Components__ - [#56](https://github.com/react-bootstrap/react-bootstrap/issues/56)

- [ ] __Accessibility__ - Each component needs to be thoroughly investigated to ensure Web Accessibility standards are being incorporated. There's a great piece of documentation by [WebAim](http://webaim.org/intro/), which is a non-profit organization and an advocate for Web Accessibility standards and implementation. The Web Accessibility standards are an important element for organizations who must meet strict guidelines required by law in both the [United States and Internationally](http://webaim.org/intro/#standards). It's important to note that seeking after these standards and implementations will not only benefit those with disabilities, but every user. For example, keyboard functionality with each of these components can be used by most people regardless of any handicaps.

  - [ ] Accordion
  - [ ] Affix
  - [ ] Alert
  - [ ] Badge
  - [ ] Breadcrumb
  - [ ] Button
  - [ ] ButtonGroup
  - [ ] ButtonToolbar
  - [ ] CollapsableNav
  - [ ] Carousel
  - [ ] CarouselItem
  - [ ] Col
  - [ ] DropdownButton
  - [ ] DropdownMenu
  - [ ] Glyphicon
  - [ ] Grid
  - [ ] Icon
  - [ ] Input
  - [ ] Interpolate
  - [ ] Jumbotron
  - [ ] Label
  - [ ] ListGroup
  - [ ] ListGroupItem
  - [ ] Media
  - [ ] MenuItem
  - [x] Modal. [#612](https://github.com/react-bootstrap/react-bootstrap/issues/612) Focus on modal dialogs.
  - [x] Modal. [#723](https://github.com/react-bootstrap/react-bootstrap/issues/723) When a Modal is open keep focus on the Modal.
  - [ ] Nav
  - [ ] Navbar
  - [ ] NavItem
  - [ ] ModalTrigger
  - [ ] OverlayTrigger
  - [ ] Pagination
  - [ ] PageHeader
  - [ ] Panel
  - [ ] PanelGroup
  - [ ] PageItem
  - [ ] Pager
  - [ ] Popover
  - [ ] ProgressBar
  - [ ] Row
  - [ ] SplitButton
  - [ ] SubNav
  - [ ] TabbedArea
  - [ ] Table
  - [ ] TabPane
  - [ ] Thumbnail
  - [ ] Tooltip
  - [ ] Well

- [ ] __Documentation__ The documentation is good in whole, but still lacks.  
The first thing to do is add an introduction page to the project. Splitting the documentation similar to Bootstrap's site would help people navigate around the web page. Also, the documentation for each component needs to be updated. Every prop we pass needs to be documented/exemplified as well.

  - [x] Code Highlighting everywhere [#94](https://github.com/react-bootstrap/react-bootstrap/issues/94)

  - [x] [#149](https://github.com/react-bootstrap/react-bootstrap/issues/149) Add an introduction page

  - [x] Prop documentation [#716](https://github.com/react-bootstrap/react-bootstrap/issues/716)

  - [ ] Split the documentation the same way Bootstrap does

  - [ ] Update per-component documentation

    - [ ] Accordion
    - [ ] Affix
    - [ ] Alert
    - [ ] Badge
    - [ ] Breadcrumb
    - [ ] Button
    - [ ] ButtonGroup
    - [ ] ButtonToolbar
    - [ ] CollapsableNav
    - [ ] Carousel
    - [ ] CarouselItem
    - [ ] Col
    - [ ] DropdownButton
    - [ ] DropdownMenu
    - [ ] Glyphicon
    - [ ] Grid
    - [ ] Icon
    - [ ] Input
    - [ ] Interpolate
    - [ ] Jumbotron
    - [ ] Label
    - [ ] ListGroup
    - [ ] ListGroupItem
    - [ ] Media
    - [ ] MenuItem
    - [ ] Modal
    - [ ] Nav
    - [ ] Navbar
    - [ ] NavItem
    - [ ] ModalTrigger
    - [ ] OverlayTrigger
    - [ ] Pagination
    - [ ] PageHeader
    - [ ] Panel
    - [ ] PanelGroup
    - [ ] PageItem
    - [ ] Pager
    - [ ] Popover
    - [ ] ProgressBar
    - [ ] Row
    - [ ] SplitButton
    - [ ] SubNav
    - [ ] TabbedArea
    - [ ] Table
    - [ ] TabPane
    - [ ] Thumbnail
    - [ ] Tooltip
    - [ ] Well

  - [x] [The list](https://github.com/react-bootstrap/react-bootstrap/issues?q=is%3Aopen+is%3Aissue+label%3A%22needs+better+docs%22) of `needs better docs` issues

    - [x] [#562](https://github.com/react-bootstrap/react-bootstrap/issues/562)
    - [x] [#470](https://github.com/react-bootstrap/react-bootstrap/issues/470)
    - [x] [#466](https://github.com/react-bootstrap/react-bootstrap/issues/466)
    - [x] [#440](https://github.com/react-bootstrap/react-bootstrap/issues/440)
    - [x] [#432](https://github.com/react-bootstrap/react-bootstrap/issues/432)
    - [x] [#428](https://github.com/react-bootstrap/react-bootstrap/issues/428)
    - [x] [#419](https://github.com/react-bootstrap/react-bootstrap/issues/419)
    - [x] [#368](https://github.com/react-bootstrap/react-bootstrap/issues/368)
    - [x] [#297](https://github.com/react-bootstrap/react-bootstrap/issues/297)
    - [x] [#282](https://github.com/react-bootstrap/react-bootstrap/issues/282) - Example with Rails
    - [x] [#233](https://github.com/react-bootstrap/react-bootstrap/issues/233)
    - [x] [#200](https://github.com/react-bootstrap/react-bootstrap/issues/200)
    - [x] [#190](https://github.com/react-bootstrap/react-bootstrap/issues/190)
    - [x] [#157](https://github.com/react-bootstrap/react-bootstrap/issues/157)
    - [x] [#129](https://github.com/react-bootstrap/react-bootstrap/issues/129)

- [ ] Do not forget to remove `warning about pre-1.0.0` API changes from Start page.