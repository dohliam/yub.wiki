# Sample engines for mods.js

If you have an idea for a search engine, site search, or other cool command that isn't included in yub.js by default, add it here so that others can add it to their mods.js file.

If it's a link to a local media site (newspaper, radio or tv station), you should add it under the appropriate section of the [Local Media](local_media) page to keep this list from getting too cluttered.

## General

* Search the TLDR man pages:

```json
  {"n":"tldr", "a":"http://www.ostera.io/tldr.jsx/#/%s", "d":"TLDR - simplified man pages online", "f":"http://www.ostera.io/tldr.jsx/"}
```

* Search WorldCat for books:

```json
  {"n":"wcat", "a":"http://www.worldcat.org/search?qt=worldcat_org_all&q=%s", "d":"WorldCat", "f":"http://www.worldcat.org/"},
```

* Search GitHub via Google:
  * alternative to `git`
  * can also use the command `> git [searchterm]` to go directly to the first result for your search

```json
  {"n":"gitg", "a":"https://www.google.com/search?q=site:github.com %s", "d":"Search GitHub via Google", "f":"https://github.com/"},
```

* Search GitHub for a specific user:

```json
  {"n":"gitu", "a":"https://github.com/search?q=%s&type=Users", "d":"GitHub User Search", "f":"https://github.com/"},
```

## Linux package managers

* Ubuntu package search:

```json
  {"n":"ubp", "a":"http://packages.ubuntu.com/%s", "d":"Ubuntu Package Search", "f":"http://packages.ubuntu.com"},
```

* Ubuntu PPA search:

```json
  {"n":"ppa", "a":"https://launchpad.net/ubuntu/+ppas?name_filter=%s", "d":"Ubuntu PPA Repository Search", "f":"https://launchpad.net/ubuntu/+ppas"},
```

* Fedora RPM search:

```json
  {"n":"rpm", "a":"https://admin.fedoraproject.org/pkgdb/packages/?motif=%s%2A", "d":"Fedora package database - Search packages (rpms)", "f":"https://admin.fedoraproject.org/pkgdb/packages/"},
```

* Arch Linux package search:

```json
  {"n":"alp", "a":"https://www.archlinux.org/packages/?sort=&q=%s&maintainer=&flagged=", "d":"Arch Linux package search", "f":"https://www.archlinux.org/packages/"},
```

* Arch Linux User Repository (AUR) search:

```json
  {"n":"aur", "a":"https://aur.archlinux.org/packages/?O=0&K=%s", "d":"Arch Linux User Repository (AUR)", "f":"https://aur.archlinux.org/"},
```
