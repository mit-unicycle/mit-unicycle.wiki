# What dis
We have a documentation website available at `[mit-unicycle.github.io](https://mit-unicycle.github.io/mit-unicycle/)`. It reflects exactly the contents of the branch `gh-pages` in the repo `mit-unicycle` You will never need to touch this branch, see below for how to change the docs.

# Editting the docs
Just go in the main branch of `mit-unicycle`, and edit whatever you want in the directory "docs". We use `mkdocs`, and you can follow [this documentation](https://www.mkdocs.org/user-guide/writing-your-docs/) for how to create content.

# Publishing the changes 
You will need to [install mkdocs](https://www.mkdocs.org/user-guide/installation/) first.
Whenever you want to publish changes, go to the root of the main branch in a terminal. Then simply run `mkdocs gh-deploy --remote-branch gh-pages`. That's it! It will automatically update the website.

Make sure you go in a private tab, as your browser cache can prevent you from seeing your changes.