I've used several tutorials to help me build this site, because I didn't know enough RoR to do it on my own. 

- Learning Rails - O'Reilly
- Rails for Zombies - Code School
- Soup to Bits - Code School
- RailsCasts - Ryan Bates
- The Rails Tutorial - Michael Hartl

For a few chapters of The Rails Tutorial, I maintained a process doing all the exercises in the example projects suggested by the tutorial, and then following along again adding code to **this** project. At one point, I hit a wall. I'd managed to add file-based image uploads by following a RailsCast. This worked locally but caused a load of errors I didn't understand when The Rails Tutorial had me push it to Heroku. Around the same time I started to develop thoughts about stripping back all the mark-up to the barest bones. This confluence of problems lead to me  missing my own deadline for release and then taking a break from development. I re-started doing the Rails Tutorial by nixing all the previous work. This allowed me to finish the tutorial (bar the last chapter which I don't think I need right now) - and by stroke of luck the tutorial taught me how to do image uploads properly, once I'd reached the last couple of chapters. 

So, with an app that looks just like The Rails Tutorial Sample App (minus Bootstrap), I need to build and extend. 


## Change one: cloud storage

The Tutorial recommends Fog for hooking up to AWS. This caused errors I wasn't sure how to debug, and more than one Stack Overflow answer pointed me towards Carrierwave-AWS. That worked simply by following its own suggested migration from Fog.


## Change two: adding markdown

Some of the static_pages would be nicer to edit if they were in markdown - significantly the StyleGuide. This [Q&A on Stack Overflow][markdown], by @Jacob, gave me the answer. I also followed @elsurudo's recommendation for using [Redcarpet][red] because it has support for Github Flavoured Markdown. I had to add `fenced_code_blocks: true` to the options hash in @elsurudo's string.

[markdown]: http://stackoverflow.com/questions/4163560/how-can-i-automatically-render-partials-using-markdown-in-rails-3/10131299#10131299
[red]: https://rubygems.org/gems/redcarpet/versions/3.3.4
