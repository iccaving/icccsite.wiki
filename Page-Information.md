There are few different types of document (roughly corresponding to different types of page on the website but 'page' is one of these types).

**Article** - Trip reports or tour reports (even expedition reports). There are a couple of special "Articles" like the calendar entry on the index page.  
**Page** - A one off page (club info for example).  
**Cave pages** - Pages containing information about a cave.  
**Caver pages** - Pages containing information about a caver.  

Each type of page has its own set of metadata and will appear in different places on the website (which are the main differences).

Common to all pages is the use of markdown. You can google for general python markdown syntax but we also have some plugins installed that emulate some aspects of github flavoured markdown. 

Firstly is the table extension to allow you to write tables in markdown using pipes and underscores (looks pretty in the raw markdown and is easy to write) that will be converted to proper html tables. 

We also have the table of contents plugin which will turn the text `[TOC]` into an indented table of contents based on the headings (h1, h2, h3 etc.) you've used on that page. 

Lastly is the task list extension. If you write a list like this:

    - [ ] Survey books?
    - [x] new drill bat?

Then the square brackets get converted into checkboxes.