### Link to a page
1. In the terminal, run `rake routes`
2. Find the page you want to link, and look at its prefix (first column)
3. Add `<%= link_to 'Link Text', PREFIX_path %>`
4. [For more info](http://jonathanhui.com/ruby-rails-3-routing)

(this essentially compiles to `<a href='PREFIX_path'>Link Text</a>`)



### Running the web app locally
1. In RubyMine, go to `Run > Run... > Development`
2. A window should pop up at the bottom to show you the server logs. If something isn't working, there'll probably be errors posted here.
3. In your browser, go to [localhost:3000](http://localhost:3000/)
4. Voila!


### Temporary way to create static pages
1. Add a `.html` or `.html.erb` file to one of the view directories (e.g. `views/pages`)
2. Go to the respective controller file (e.g. `controllers/pages_controller.rb`) and create a method to render your view:

    ````
    def new_method
      render 'pages/new_view.html.erb'
    end
    ````
3. Go to `config/routes.rb` and add a `GET` route:

    ````
    get 'pages/my_new_route', to: 'pages#new_method'
    ````
4. Open up the terminal in RubyMine and run `rake routes` to see if your new route has been added


### Which file is what
* Note that in your `views` folder, there are subfolders that correspond to our models (teams, users, pages--which is just the homepage).
* **index.html.erb** - general page for those models. often used to list out all the teams/users in the database
* **show.html.erb** - "profile" page. displays information about a specific team/user
* **edit.html.erb** - modify information for a specific team/user
* **new.html.erb** - create a new team/user. the edit/new pages for users should be under the `devise/registrations` directory
* css/javascript files are in the `assets` directory. we're using [coffeescript](http://coffeescript.org/), which is just syntactic sugar on javascript (easier to read/write), and [SASS](http://sass-lang.com/) for styling, although you can write plain CSS within those files.


### Pulling changes from GitHub
1. Open terminal and type `cd ~/recipe`
2. If you have any uncommitted changes, you must either commit them (steps 1-3 below) or stash them (`git stash`)
3. Pull changes: `git pull origin master`
4. If you stashed changes, run `git stash pop`


### Pushing your changes to GitHub
1. Open terminal and type `cd ~/recipe`
2. Add the files you've modified/created. You can run `git status` to see what files you've changed. In general, you should be pushing frequently to the repo, so you can usually do `git add -A`
3. Commit your files: `git commit -m "Message about your commit"`
4. Push to the remote branch: `git push -u origin master` (note, if you run this once, subsequent pushes can be done by calling `git push`)

* **NOTE**: Pls provide detailed commit messages, e.g. what you worked on, what's finished, unfinished, etc.
* [Simple git guide](http://rogerdudler.github.io/git-guide/)
* [A little more detailed git guide](https://git-scm.com/book/en/v2)