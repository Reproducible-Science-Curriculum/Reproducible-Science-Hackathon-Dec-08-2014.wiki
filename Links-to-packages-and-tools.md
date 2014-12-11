There are a lot of great packages and tools being developed to help with reproducible research and data analysis. These are links to some we've seen and loved in the workshop.

### [D3](http://d3js.org) / Javascript for interactive graphics

Scott Murray's [D3 tutorials](http://alignedleft.com/tutorials/d3) and [book](http://www.amazon.com/exec/obidos/ASIN/1449339735)

[Eloquent Javascript book](http://eloquentjavascript.net/)

[CoffeeScript book](https://pragprog.com/book/tbcoffee2/coffeescript)

**JSfiddle**
Great online tool for learning html/css/javascript.
<http://jsfiddle.net>
 
**R/qtlcharts**, Karl Broman, Software for interactive graphics for quantitative trait locus mapping in experimental crosses; some tools have value more generally. <http://kbroman.org/qtlcharts>

**Karl's other D3 examples** <https://www.biostat.wisc.edu/~kbroman/D3>

### Darin London's Docker Containerized Sequence Alignment

Using Docker and fig, you can rerun an alignment of Plasmodium raw data against a reference Plasmodium file.
[docker_bwa_aligner](https://github.com/dmlond/docker_bwa_aligner)
[darin's docker registry](https://registry.hub.docker.com/u/dmlond)

Here is an extension of the above that creates 'agents' that can run as daemons listening to a MongoDB for 'Tasks' to run.  It extends the core bwa_aligner images to create new features, and images.
[mongo_agent_aligner](https://github.com/dmlond/docker_bwa_aligner/tree/master/mongo_agent_aligner)

[fig.sh](http://www.fig.sh)
[Docker](http://www.docker.com)

### Ideas for wrapping command-line docker commands as Mac OSX App

- [Appify UI](https://github.com/subtleGradient/Appify-UI) - 
  "Create Mac apps. Use HTML5 for the UI. Script it with anything. Can not possibly be simpler."
  (Based on [this script](https://gist.github.com/mathiasbynens/674099).)
- Also AppleScript:
  [Example shell command called from AppleScript](https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptX/Concepts/work_with_as.html); you can save any AppleScript as an app.
- Instead of AppleScript, one can also use JavaScript. [Here's an example](http://datadrivensecurity.info/blog/posts/2014/Nov/os-x-yosemite-r-apps/)
- [Platypus](http://www.sveinbjorn.org/platypus) \[[github](https://github.com/sveinbjornt/Platypus)\] is more comprehensive than the above; includes the ability to make an installer.

- [AppJS](http://appjs.com/) uses [Node.JS](http://nodejs.org/download/).

### Maker

* [Repo](https://github.com/richfitz/maker)
* [What's wrong with make (IMO)](https://github.com/richfitz/maker/blob/master/doc/reproducible_research.md)
* [Analysis with maker](https://github.com/richfitz/wood_maker), vs [with make](https://github.com/richfitz/wood_maker)

### Organisation

* [Carl Boettiger's template](https://github.com/cboettig/template)
* [Lesson on project layout](nicercode.github.io/blog/2013-04-05-projects/)

### Misc other tools

* [ghwiki](https://github.com/richfitz/ghwiki) - very hacky helpers for working with a GitHub wikis to store project outputs.
* [Notes](http://stat545-ubc.github.io/bit004_stat545-use-of-github.html) from Jenny Bryan on the use of GitHub in a graduate course on data analysis, [STAT 545](http://stat545-ubc.github.io) at UBC