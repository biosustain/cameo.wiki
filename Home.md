# Cameo Wiki

## Developer's guide

### Logging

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

if you want to restrict logging to particular module.