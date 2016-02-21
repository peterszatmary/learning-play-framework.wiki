# Deploy using Heroku Git

Written with my friend and colleague Patrick.

* Go to [Heroku page](https://dashboard.heroku.com/apps) and create your project free (for free you have 1 Dyno available)
* Install the Heroku Toolbelt https://toolbelt.heroku.com/
* If you haven't already, log in to your Heroku account and follow the prompts to create a new SSH public key.
* Dont forget to put your generated SSH public key into project repo via web page for SSH access of course

```
#!shell

heroku login
```

Clone the repository

Use Git to clone senacorke's source code to your local machine.


```
#!shell

 heroku git:clone -a nazovProjektu
```

* or use 

```
#!shell

heroku create
```

to create new application from commandline (i preffer do it from web page)
Deploy your changes

* i required to create "origin" in this case it will be called "heroku" (it is possible to create more origins with different names and adresses)

```
#!git
git remote add heroku git@heroku.com:nazovApky.git

```
check of all remotes via command

```
#!git
git remote -v

```

deleting of remote is viable via command

```
#!git
git remote rm nameOfOrigin

```


Make some changes to the code you just cloned deploy them to Heroku using Git.
* you also need to create an remote with name for example "heroku", you will use that origin for push command later

*  then you can verify the remote in your git configuration as well:


```
#!git

 git remote -v
heroku  https://git.heroku.com/falling-wind-1624.git (fetch)
heroku  https://git.heroku.com/falling-wind-1624.git (push)
```


```
#!shell

 git init
 git add .
 git commit -am "make it better"
 git push heroku master
```

* for Play framework is already in Heroku proc.file there, so everything happens automaticcaly

* how to deploy:: [https://devcenter.heroku.com/articles/git](https://devcenter.heroku.com/articles/git)