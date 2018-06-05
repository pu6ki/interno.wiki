Here are the several simple steps you should do in order to contribute to ***interno***:

1. Fork the project
2. Download a copy from your GitHub:

    ```bash
    $ git clone https://github.com/{username}/interno
    ```
    (where `{username}` is your GitHub username)
3. Create a dedicated branch:

     ```bash
     $ cd interno/
     $ git checkout -b new_feature
     ```
4. Setup Rails requirements by running `bundle install`
5. Initialize the database:

    ```bash
    $ rake db:migrate
    ```
6. Write your code by following [the Ruby on Rails style guide](https://github.com/rubocop-hq/rails-style-guide)
7. Commit your changes:

    ```bash
    $ git commit -a
    ```
8. Update your branch:

    ```bash
    $ git checkout master
    $ git pull --rebase
    $ git checkout new_feature
    $ git rebase master
    ```
9. Push your changes:

    ```bash
    $ git push origin new_feature
    ```