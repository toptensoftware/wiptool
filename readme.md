# WIP Tool

A simple tool for quick work-in-progress edits of installed npm modules.

## The Problem

You're working on a node project and realize one of your dependencies
needs a fix or enhancement and you want to develop/test it in the 
context of your current project.

There are several ways to do this, each with caveats:

* Edit the project in `node_modules` directly and then manually apply
   the changes back to the repository.  Caveat - npm operations can
   overwrite your changes and you need to manually apply changes. Don't do this. 
* Git clone the repository directly into `node_modules` and then commit
   when edits are finished.  Caveat - npm operations can overwrite 
   your changes.
* Use `npm link` to reference your external project.  Caveat - since the
   linked module has its own `node_modules` you run the risk of
   dependency resolution conflicts as well as the real possibility
   of multiple copies of dependent libraries being loaded (which can
   definitely break some packages).
* Use [YALC](https://github.com/wclr/yalc).  Caveat - requires some
   up-front configuration.


## The Solution

WIPTool is intended for quick edits of dependent npm packages.  Here's
how it works...

Run WIPTool, passing the name of an already installed module to work on.

```bash
npx @toptensoftware/wiptool <module>
```

This will:

1. Read the project's package.json to find the git repo
2. Clones the repo into `./@wip/<module>`
3. Replaces `./node_modules/<module>` with a symlink to the clone
4. Links `./@wip/node_modules` to `./node_modules`
   
This means:

* You can now edit the project in the `./@wip/<module>` directory
* It's a real git clone so you can commit/push/branch etc...
* Any edits will be immediately available to the main project since the
  project's `node_modules/<module>` points to the clone
* Dependency resolution works as before since walking up from the cloned
  module location finds the link from `@wip/node_modules` to the real 
  `node_modules`.
* You're changes will never be accidentally overwritten by npm since they're
  no longer in the `node_modules` folder.
* You're project is easily located in the `@wip` folder, and not hidden
  amongst possibly hundreds of other packages.
* Find-in-files and Ctrl+P in VS Code will match files in the WIP module
  since it's no longer in `node_modules` which is typically ignored due
  to `.gitignore`.
* The only catch: don't accidentally commit the `@wip` folder (see below
  for tweaks to prevent this).

Once you've finished your edits and have committed all your changes you
can clean up using the command line args described below, or you can just 
nuke the @wip folder:

```bash
rm -rf @wip
npm update <module>
# or: npm update
# or: npm install 
```

## Regular Usage

For one-off usage, the above works just fine - just be sure not
to commit `@wip` to your main project.

If you're using this tool regularly and want to keep @wip packages
live while committing to the main project, you should add `@wip`
to your `.gitignore` file

eg:

```txt
node_modules
@wip
```

Also, since the above will cause `@wip` to be excluded from file search
in VS Code, you might like to add the following to `.vscode/settings.json`:

```json
{
  "search.useIgnoreFiles": false,
  "search.exclude": {
    "**/node_modules": true,
    "**/@wip/**/node_modules": true,
    "**/@wip/**/.git": true
  }
}
```

## Installation

Option 1 - don't install. 

You can run WIP tool directly without installation using `npx`

```bash
npx toptensoftware/wiptool ...
```

Option 2 - install it globally:

```bash
npm install -g toptensoftware/wiptool
wiptool  ...
```

Option 3 - install as a dev dependency:

```bash
npm install --save-dev toptensoftware/wiptool
npx wiptool ...
```

## Usage

Clone an installed module for wip work:

```bash
wiptool <module-name>            
```

Remove a WIP clone and reinstall

```bash
wiptool <module-name> --undo     
```

Relink every clone currently under ./@wip  (for recovery after npm install has meddled with links)

```bash
wiptool --relink                 
```

Relink just one package from its existing clone:

```bash
wiptool <module-name> --relink   
```

## License

MIT &copy; 2026 Topten Software - see [LICENSE](./LICENSE) for details.