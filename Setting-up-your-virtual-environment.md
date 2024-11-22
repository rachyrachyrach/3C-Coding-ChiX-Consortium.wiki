This follows along [video 1](https://youtu.be/bGWVAu6y7Wg). 


***

- [Virtual Environment](#vim)

   -[Start Virtual Environment](#start-virtual-environment)

    -[Install django](#install-django)

    -[git](#git)


# Virtual Environment

 1. Make virtual environment for Django
    Make sure you're in the correct directory of the clone:
```
/Users/rachael/git/mollymatch_site
```

 2. This is only used once to create the environment

```
python3 -m venv .venv
```

## Start Virtual Environment
 3. Start your python environment. 

```
source .venv/bin/activate
```

 4. You will be in your environment by seeing the `.venv` We always want to be in the virtual environment to build our site so all the libraries will match.
```
(.venv) rachael@Rachaels-MacBook-Pro mollymatch_site % 
```
## Install django
    
 5. Installing Django! `requirements.txt` installs the needed files for Django.

     cd to similar path. Make sure you're in the `site` folder:
```
/Users/mollymatch/git/mollymatch_site/site
```

 6. Install `requirements.txt` `-r` means you're installing the requirements.
```
python3 -m pip install -r site/requirements.txt
```

 7. Run your django server.
```
python3 manage.py runserver
```

 8. Now you can view the site locally
```
http://127.0.0.1:8000/
```

![browser](https://github.com/rachyrachyrach/3C-Coding-ChiX-Consortium/blob/master/docs/images/screenshot_localhost.jpg)

 9. `(.venv)` means you are in your virtual environment. To exit use deactivate.

```
(.venv) mollymatch@Rachaels-MacBook-Pro mollymatch_site % deactivate 
mollymatch@Rachaels-MacBook-Pro mollymatch_site %  
```

## Git
 10. Pushing commits with Git. 
    Git has different stages to upload the final code to Github.
    Some hints with command line. To see a recursive directory use this:
```
ls -alR
```
 11. Here is an example of my mollymatch_site directory with `ls -alR`.
   
```
mollymatch@Rachaels-MacBook-Pro mollymatch_site % ls -al
total 16
drwxr-xr-x   8 mollymatch  staff   256 Nov 22 22:06 .
drwxr-xr-x   3 mollymatch  staff    96 Nov 22 20:39 ..
drwxr-xr-x  15 mollymatch  staff   480 Nov 22 22:37 .git
-rw-r--r--   1 mollymatch  staff    55 Nov 22 20:39 .gitignore
drwxr-xr-x   6 mollymatch  staff   192 Nov 22 20:51 .venv
-rw-r--r--   1 mollymatch  staff  1811 Nov 22 22:36 README.md
drwxr-xr-x   3 mollymatch  staff    96 Nov 22 22:06 docs
drwxr-xr-x   6 mollymatch  staff   192 Nov 22 20:56 site
mollymatch@Rachaels-MacBook-Pro mollymatch_site % 
```
 12. `git fetch` retrieves the server's state

```
git fetch
```

 13. `git status` shows status of files
```
mollymatch@Rachaels-MacBook-Pro mollymatch_site % git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
mollymatch@Rachaels-MacBook-Pro mollymatch_site % 
```

 14. `git pull` will pull down any changes on github

```
mollymatch@Rachaels-MacBook-Pro mollymatch_site % git pull
Already up to date.
mollymatch@Rachaels-MacBook-Pro mollymatch_site % 
```
 15.  To upload a file use `git add filename`. This will put it in "staging".
```
git add filename
```
 16.  `git commit` gets the code ready. `-v` will open your default editor in command line like "Vim". If you instead use `git commit -m`, it will not open an editor and you only commit the code and message.

```
git commit -v 
    
or 

git commit -m "Your commit message"
```

 17.  Finally push it on Github
```
git push origin master
```

***

Other:
The .venv file is ignored on Github. We created .gitignore which has files that we do not want uploaded to our repository. 

Creating your branch for testing!
==================================
1. Go to your git folder. Mine is mollymatch_site
``` 
git fetch
```

2. 
```
git pull
```

3. I'm adding a widget to test but don't want to merge it with our main code until I see it work. I named my branch fabriik_weave
```
git checkout -b fabriik_weave
```
4. Activate your virtual environment to test on your localhost
```
source .venv/bin/activate
```
5. Check to see if you need any updates
```
python3 -m pip install -r site/requirements
```
6. Launch your local server
```
python3 manage.py runserver
```

***

Editing MollyMatch.com using VS Code & Django on your computer
=============================================
1. `base.html` is where we input the script block.
```
{% block scripts %}
  <!--Put JavaScript here -->
{% endblock %}
```
![browser](https://github.com/rachyrachyrach/3C-Coding-ChiX-Consortium/blob/master/docs/images/django_base_javascript.jpg)


 2.Insert the Fabriik Weave Javascript code into exchange.html This is inserted into the block. I will update this for a better description on how blocks work. I believe we used block.super so that it only shows up on the exchange.html page. 
![browser](https://github.com/rachyrachyrach/mollymatch_site/blob/master/docs/images/exchange_weave.jpg)

```
{% block scripts %}
{{ block.super }}
<script
  src="https://weave-widget.fabriik.com/weave.min.js"
  data-weave-url="https://weave-widget.fabriik.com"
  data-weave-api-key="fwk_fp_99cdde7270695996db6c13b9215aa33b7725f4e26a93e5d61f233c9b30a898bd"
  data-weave-default-addresses='{"BSV": "1N39gHu1u7TP4WoAkEz9ANDgRMs9aLU1Xz"}'>
</script>
<script>
  window.onload = function(){
  const btn = document.querySelector('#weave-trigger');
  btn.addEventListener('click', () => {
    weave.show();
  });}
</script>
{% endblock %}
```
 3. Check how it looks locally at the address: 
```
http://127.0.0.1:8000/exchange/
```
![browser](https://github.com/rachyrachyrach/3C-Coding-ChiX-Consortium/blob/master/docs/images/localhost_django_mollymatch_weave.jpg)




![browser](https://github.com/rachyrachyrach/3C-Coding-ChiX-Consortium/blob/master/docs/images/merge_pull_request.jpg)
