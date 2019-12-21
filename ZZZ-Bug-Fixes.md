### --- Version 2.0.2
### --- Version 2.0.1
- [CHANGED: IDE: error handling with "delete images on save" (missing string delimiter) - fixes #231](https://github.com/RaiMan/SikuliX1/commit/205b231cd1efe38afc57ea1acd90c38113aaa861)
- [FIXED: Handle the ocassionally occuring ClassNotFoundException on cleanUp ](https://github.com/RaiMan/SikuliX1/commit/c856f5097c83232b4cf52f25a0b3877e180efc06)
- [FIXED: Correctly synchronize UI and other threads when opening a popup (IDE hang-up on save - issue #229)](https://github.com/RaiMan/SikuliX1/commit/f09c03b0a32beee02254b4f68bfb06bb48c6744a)
- [CHANGED: IDE: capture: Add some delay to give IDE some time to vanish.](https://github.com/RaiMan/SikuliX1/commit/be7f1c10aa936757edc226b6fd16677944392ab0)
- [FIXED:  startup: suppress Java warnings (jython, javax.swing, javascript) and use inside same java executable as outside](https://github.com/RaiMan/SikuliX1/commit/9d57cf1dc0925a93aab389141bf4a2c1a1ee2067)
- [CHANGED: Jython: all site-packages content should go to front of sys.path (also sites.text content)](https://github.com/RaiMan/SikuliX1/commit/9c92aa2d9c8c464ebb182f864f4a25d76103bfc4)
- [CHANGED: IDE: handling if no Jython nor JRuby available (issue #213) ](https://github.com/RaiMan/SikuliX1/commit/947b585ae4e88c0ddacf78ad0ef55144e7849866)
- [CHANGED: IDE: Splash/About with Sikulix and Java version](https://github.com/RaiMan/SikuliX1/commit/88ef287a21112451e82a655461b2e3b7d8b5946c)
- [CHANGED: Always throw exception if in headless mode, not only when running IDE](https://github.com/RaiMan/SikuliX1/commit/7b1b658d52e999bd529488c85a98777ad8a6508c)
- [FIXED: possible NPE with multi-monitor at start-up](https://github.com/RaiMan/SikuliX1/commit/c280717b9b9fab2e92610832ed6b8f0c216de112)

### --- Version 2.0.0
[look here for a list of fixes](https://bugs.launchpad.net/sikuli/+bugs?field.searchtext=&orderby=-importance&field.status%3Alist=FIXRELEASED&assignee_option=any&field.assignee=&field.bug_reporter=&field.bug_commenter=&field.subscriber=&field.structural_subscriber=&field.milestone%3Alist=63602&field.tag=&field.tags_combinator=ANY&field.has_cve.used=&field.omit_dupes.used=&field.omit_dupes=on&field.affects_me.used=&field.has_patch.used=&field.has_branches.used=&field.has_branches=on&field.has_no_branches.used=&field.has_no_branches=on&field.has_blueprints.used=&field.has_blueprints=on&field.has_no_blueprints.used=&field.has_no_blueprints=on&search=Search)