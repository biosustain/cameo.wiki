# Developer's guide

## Tools

We highly recommend [PyCharm](https://www.jetbrains.com/pycharm/) for developing cameo.

## Styleguide

Cameo code pretty much follows [PEP8](https://www.python.org/dev/peps/pep-0008/). Lines with > 72 character are ok though. It is safe to use PyCharm code reformatting feature for keeping things tidy and PEP8 conform. We also recommend enabling code reformatting in the commit menu (see screenshot below).

![PyCharm reformatting option](https://www.dropbox.com/s/gnx6yvn2b6ci0jv/Screenshot%202015-07-27%2017.14.33.png?dl=1)

## Documentation

Cameo docstrings follow [numpy's docstring convention](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt) because they're human readable (unlike ReStructuredText). Documentation generated with sphinx automatically generates ReStructuredText using the [napoleon](https://pypi.python.org/pypi/sphinxcontrib-napoleon) extension. 

## Logging

This is the preferred way of logging in cameo:

    import logging
    logger = logging.getLogger(__name__)
    logger.debug('Some debug information ...')
    logger.info('Some useful information the user might want to see ...')

Access to all of cameo's logs inside a script or a Jupyter notebook can be enabled through

    import logging
    logger = logging.getLogger('cameo')
    logger.setLevel(logging.INFO)  # or logging.DEBUG, logging.ERROR, etc.

or

    logger = logging.getLogger('cameo.strain_design.pathway_prediction')

if you want to restrict logging to a particular module.