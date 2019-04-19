Site Name: [~site_name~]  
Repo Name: [~repo_name~]  
WPE Install Name: [~wpe_name~]  
DeployHQ Name: [~deployhq_name~]  
Theme Name: [~theme_name~]

--

# Development Notes

[~site_name~] uses git for version control ([see repo](https://github.com/billerickson/[~repo_name~])). Version control allows us to track codebase history, maintain parallel tracks of development, and collaborate without stomping out each other's changes.

We use the feature branches for active development, and the `master` branch for releases.

## Table of Contents
- [Structure](#structure)
  - [Core Functionality Plugin](#core-functionality-plugin)
  - [Theme](#theme)
  - [Code Compiling](#code-compiling)
  - [File Organization](#file-organization)
- [Pushing changes using DeployHQ](#pushing-changes-using-deployq)
- [Pushing changes using WPEngine git push](#pushing-changes-using-wpengine-git-push)
- [Small change workflow](#small-change-workflow)
- [Feature contribution workflow](#feature-contribution-workflow) 

### Structure

#### Core Functionality plugin
Any functionality that is theme-independent belongs in the Core Functionality plugin. This includes registering custom post types, metaboxes, widgets... Anything a user would reasonably expect to still exist after changing themes. [More information.](http://www.billerickson.net/core-functionality-plugin/)

We're using [Advanced Custom Fields](advancedcustomfields.com) for metaboxes, and using the [Local JSON feature for version control](https://www.billerickson.net/acf-json-with-git/). Field editing is disabled in production, but can be enabled in your local / development / staging environment by adding `define( 'WP_LOCAL_DEV', true );` in wp-config.php

#### Theme
Any theme dependencies on functionality plugins should be built with the use of `do_action()`, `apply_filters()`, or `function_exists()`.

**In short**, changing to the default theme should not trigger errors on a site. Nor should disabling a functionality plugin - every piece of code should be decoupled and use standard WordPress paradigms (hooks) for interacting with one another.


#### Code Compiling
We are using [CodeKit](https://codekitapp.com/) to compile and compress SCSS into minified CSS, and JS into a combined and minified JS file. You can use an alternative tool (ex: [Prepos](https://prepros.io/) or [gulp](http://gulpjs.com/)) but make sure to configure it to match the file organization below.

#### File Organization

Project structure unity across projects improves engineering efficiency and maintainability. We believe the following structure is segmented enough to keep projects organized—and thus maintainable—but also flexible and open ended enough to enable engineers to comfortably modify as necessary. All projects should derive from this structure:

```
|- assets/
|  |- images/ ____________________________ # Theme images
|  |- fonts/ _____________________________ # Custom/hosted fonts
|  |- icons/ _____________________________ # SVG Icons
|  |- js/
|    |- src/ _____________________________ # Source JavaScript
|    |- global-min.js ____________________ # Concatenated and Minified JavaScript
|  |- css/
|    |- main.css _________________________ # Concatenated and Minified CSS
|    |- editor-style.css
|  |- scss/ ______________________________ # See below for details
|- inc/ __________________________________ # PHP classes and files
|- partials/ _____________________________ # Template parts
|- templates/ ____________________________ # Page templates
```

The `scss` folder is described separately, below to improve readability. It is based on [How to structure a Sass project](http://thesassway.com/beginner/how-to-structure-a-sass-project):

```
|- assets/scss/
|-- modules/              # Common modules
|   |-- _helpers.scss     # Helper mixins
|   ...
|
|-- partials/             # Partials
|   |-- _base.scss        # global project variables + import modules and vendors
|   |-- _reset.scss       # Reset
|   |-- _style-guide.scss # Main style guide for the site
|   ...
|
|-- vendor/                 # CSS or Sass from other projects
|   |-- _include-media.scss
|   ...
|
|-- main.scss            # primary Sass file for frontend
|-- editor-style.scss    # styles that apply only to backend editor
```

### Pushing changes using DeployHQ

We are using DeployHQ for code deployment. You can access the project here: https://[~deployhq_name~].deployhq.com

We are currently using a free account and are limited to 10 deployments per day. 

### Pushing changes using WPEngine git push

We use [WPEngine's git push](https://wpengine.com/git/) feature for pushing changes. First, provide your public key to a site administrator, so they can [give you git push access](https://wpengine.com/support/set-git-push-user-portal/). You should be able to access your keys at github.com/{your-username}.keys

Then add the following remote:

```
git remote add production git@git.wpengine.com:production/[~wpe_name~].git
```

You can push code changes to production using: `git push production master`.  For feature branches that require review, it's recommended that you copy the production site to a development or staging environment ([more information](https://wpengine.com/support/development-workflow-best-practices/)), and push your changes there first. Once approved, these changes can be merged to master and pushed to production.

### Small Change Workflow
This approach can be used for small changes that need to go live immediately. 
1. Make sure you have an up-to-date copy of the repo locally (`git pull origin master`)
2. Make your small change directly to the master branch
3. Push to GitHub (`git push origin master`)
4. Using DeployHQ, push the changes to the staging environment for review.
5. Once approved, use DeployHQ to push the changes to production

### Feature Contribution Workflow
For larger features that will take time to implement, require extensive review, and/or have multiple people working on it, it's highly recommended you make your code changes in a separate branch. Once approved, this branch can be merged into master.
1. [Create an issue](https://github.com/billerickson/[~repo_name~]/issues/) for your bug/feature if one doesn't already exist
2. Make sure you have an up-to-date copy of the master branch locally. `git pull origin master`
3. Create a branch from `master` with the name matching the issue number. For instance, for issue #30 we would run `git branch issue/30`. Then checkout the branch: `git checkout issue/30`
4. Make your code changes to this branch
5. Submit a pull request describing the change and citing the original issue number.
6. If any changes are needed to your patch, make them to your branch and push up (`git push origin issue/30`). They will automatically appear in the pull request
7. This branch can be deployed to staging for review.
8. Once the pull request is approved, the code will be merged into `master`. You may safely delete your branch.

