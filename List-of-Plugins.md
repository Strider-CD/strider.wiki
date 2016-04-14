If your project matches the detection rules of a plugin, the associated commands are run. If no plugins are matched, then nothing is run, and the build fails.

As of v1.6.0, Strider has a built-in plugin manager available to admins from which plugins can be installed, uninstalled, and upgraded. The official plugin index used by the plugin manager can be viewed here https://github.com/Strider-CD/ecosystem-index/blob/master/plugins.yml

# Installed by Default

### default (node)

**detection rules**

- presence of `package.json`

**prepare commands**

- ``npm install``

**test command**

- `npm tests`
 
### [strider-python](https://github.com/Strider-CD/strider-python)

**detection rules**
- presence of `requirements.txt`

**prepare command**
- `pip install`

**test command**
- `./setup.py test`

### [strider-sauce](https://github.com/Strider-CD/strider-sauce)

### [strider-custom](https://github.com/Strider-CD/strider-custom)

This plugin allows you to run custom scripts 
- before cloning the repo
- after cloning before testing
- as tests
- as deploy
- as cleanup

Exiting any of the scripts with a non-zero value with report a failed test.  To check the return value of commands (such as other scripts) you run in the script check the $rc and exit accordingly:

```
./failingScript.sh
rc=$?
if [[ $rc != 0 ]] ; then
    echo 'failingScript failed'
    exit $rc
fi
```

### [strider-env](https://github.com/Strider-CD/strider-env)

# Other plugins

### [strider-jshint] (https://github.com/TopTechPhoto/strider-jshint)

### [go-strider](https://github.com/Strider-CD/go-strider)

### [strider-qunit](https://github.com/Strider-CD/strider-qunit)

### [strider-browserstack](https://github.com/Strider-CD/strider-browserstack)

### [strider-jelly](https://github.com/Strider-CD/strider-jelly)

### [strider-travis](https://github.com/Strider-CD/strider-travis)

### [strider-android](https://github.com/crokita/strider-android)

### [strider-github-oauth](https://github.com/smashwilson/strider-github-oauth)

### [strider-aws-codedeploy](https://github.com/flxbe/strider-aws-codedeploy)

**detection rules**
- presence of `.travis.yml`