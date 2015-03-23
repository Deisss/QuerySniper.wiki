Here is a basic example, described step by step.

## Knowing what you want

Before anything, you need to ask yourself what you want. As we take the front page example:  
"Whe want to know all projects related to given user id"

We take this database schema as base (you can find it in example folder, it's a MySQL Workbench file, but you have _*model.sql_ and _*data.sql_ if you want to import them directly:

![The database schema](http://www.kirikoo.net/images/14Anonyme-20150323-181522.png)

## Starting QuerySniper

QuerySniper will first start on a front page (you need of course to follow installation instruction before this, they are on the front page of the project [here](https://github.com/Deisss/QuerySniper)):

![Home page](http://www.kirikoo.net/images/14Anonyme-20150323-203828.png)

Clicking the **let's get started** will do the same as clicking on **Create Visual** on top left corner. Click on it.


## Create Visual

Now you've arrived on visual creation page, let's explain a little bit:

  * You need to create the sequence of SELECT which will run one after the other, to complete the full request.
  * In this example, you need to start from users, and go to project_has_users for finally arriving on project.

Let's push the big "+" button on the left, you should see this:

![First try](http://www.kirikoo.net/images/14Anonyme-20150323-204629.png)

Now change in the table select for the table **users**. And push again the big blue "+" button.

Let's say at this point you get lost, you don't know what would be the next table to select. The field table gives you the full list of tables possible, not only the good one, but all of them.

You have two way of achieving a help here: first of all, select a table, if something appears in the query field below, something like that:

![Query Sniper Auto complete](http://www.kirikoo.net/images/14Anonyme-20150323-204941.png)

It means the system could find a foreign key linking this table with previous one (user here). Here you can see it automatically set _user\_id IN {{\_\_parent\_\_.id}}_ The {{ and }} are delimiters to indicate something to replace, while __parent__ means "get the result in parent, and id "get the id in this parent'. You could of course set for example _{{\_\_parent\_\_.\_\_parent\_\_.user_id}}_ if you want to get previous previous result.

The second way, can be a much better help, is by clicking the help button:

![Query Sniper Helper Button](http://www.kirikoo.net/images/14Anonyme-20150323-205212.png)

This list is different as the system only select key relationship for the previous table _user_. You can then, select the good one in the list.

Continue by selecting in this step _project\_has\_users_ and create another step, selecting the table _projects_ like this picture suggest:

![The query](http://www.kirikoo.net/images/14Anonyme-20150323-181539.png)

Hit the create button at the bottom, and tadaaaa!

![The results](http://www.kirikoo.net/images/14Anonyme-20150323-181554.png)

You can see here, for the _user.id = 10_ initial restriction, the system could find 4 projects in relation with this user, and everytime the user has the role _user_.


## Change

Now you got the result page, try double click on one rounded square. Yup, you can edit the entry if you need!

Note that, in edit/delete mode, the system will try, but cannot guarantee the success (in this case you may have a SQL error message appearing).