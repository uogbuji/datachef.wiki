# Data Chef developer notes

## Preparation

You need Github & PyPI update access.

Actually at present, until pandoc supports Python 3, generate an RST README by hand and then paste it into setup.py, as discussed below.

## Release

    #Update README.md
    vi README.md
    #Generate RST from MD
    pandoc -t rst README.md > /tmp/README.rst 
    #Next copy the contents of /tmp/README.rst into the LONGDESC constant in setup.py
    #Upload to PyPI Test
    python setup.py sdist upload -r pypitest

Now check the [updated package page](https://testpypi.python.org/pypi/datachef). For example if you're seeing raw RST description rather than HTML, it might be a [link whitelist issue](http://stackoverflow.com/questions/16367770/my-rst-readme-is-not-formatted-on-pypi-python-org).  Once it looks all good, proceed to the real release.

    #Upload to PyPI
    python setup.py sdist upload -r pypi
    #Select tag name, update according to released version
    export RELEASETAG=v0.3.4 #This works for bash. Tweak to taste.
    #Tag release
    git tag -a $RELEASETAG -m "Release of version $RELEASETAG" #Must be double, not single quotes
    #Push the tag to Github
    git push origin $RELEASETAG
    #Hmm how about git push --tags origin master ?
    #Bump version for next release
    vi lib/version.py

Note: if you make a mistake tagging you can undo it using:

    git tag -d $RELEASETAG
    git push origin ":refs/tags/$RELEASETAG"

Assumes you've set up `index-servers` in [`~/.pypirc`](https://docs.python.org/2/distutils/packageindex.html#pypirc) akin to:

    # Tells distutils what package indexes you can push to
    [distutils] 
    index-servers =
        pypi
        pypitest

    # authentication details for live PyPI
    [pypi]
    repository: https://pypi.python.org/pypi
    username: {{your_username}}
    password: {{your_password}}

    # authentication details for test PyPI
    [pypitest]
    repository: https://testpypi.python.org/pypi
    username: {{your_username}}
    password: {{your_password}}
