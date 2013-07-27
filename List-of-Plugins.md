If your project matches the detection rules of a plugin, the associated commands are run. If no plugins are matched, then nothing is run, and the build fails.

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

### [strider-env](https://github.com/Strider-CD/strider-env)

# Other plugins

### [go-strider](https://github.com/Strider-CD/go-strider)

### [strider-qunit](https://github.com/Strider-CD/strider-qunit)

### [strider-browserstack](https://github.com/Strider-CD/strider-browserstack)

### [strider-jelly](https://github.com/Strider-CD/strider-jelly)

### [strider-travis](https://github.com/Strider-CD/strider-travis)

**detection rules**
- presence of `.travis.yml`