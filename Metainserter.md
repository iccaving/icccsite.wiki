It finds Jinja-style tags of the format "{{ example }}" in a page and replaces them with something specified in the articles metadata.data dictionary. (if you've used jinja or some other templating language then it's the same as that). The metadata tag is a script tag on each article with the ID of "metadata". The data dictionary's keys will (if they are encased in the double curly braces) be replaced with the value paired to that key (sans curly braces). For example if the dictionary was:

      {"cave":"easegill"}

Then anywhere in the article the string "{{ cave }}" will be replaced with "easegill".

You might be able to see how the metadata is added by looking at the jinja code above. Essentially another plugin has already added it to the articles metadata, specifically to "data" in the metadata dictionary. For example in the cavepeeps plugin:

    try:
        article.data["allpeople"] = outallpeople
    except:
        article.data = {}
        article.data["allpeople"] = outallpeople

For each article we have generated a string containing a list of people who went on that trip called "outallpeople". We add it to "article.data" which is just a dictionary. The key is the string we want to replace and the value is the string we'll replace it with. In this case "{{ allpeople }}" will be replaced with whatever the string "outallpeople" resolves to (a list of names).

Any other plugin can do this. Just add to the "data" dictonary in an article object and metainserter will do the rest.