Authsome uses React for all frontend development. Always keep good practices in mind when working with React and follow this general directory structure:
* hooks:
  * Put all the React hooks here
  * etc:
    * Put general-use and frequently-used hooks here
* info_pages:
  * This is where the React information-related views go (about, support, etc.)
  * **This folder will be moved soon to views/info_pages**
* widgets:
  * General-use modular UI components go here
  * modals:
    * This is where any modal components will go
  * nav:
    * This is where navigation-related components go

Biggest rule: **NEVER EVER put an unnecessary file within the root of src!!!** This contributes to clutter and it's rare for a new file to make it into there.