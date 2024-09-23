# ReadTheDocs Admin Setup

A few notes on the ReadTheDocs setup used in the intersect-architecture
repository.

### RTD Portal Page

 1. Admin page is under `naughtont` account (happy to move/migrate)
    and points at the GitHub public repository.
     - https://readthedocs.org/projects/intersect-architecture/

    ![RTD portal](../images/rtd-admin-setup-screencap0.png)

### RTD Config File

 2. Repository configurations are maintained in top-level file
    `.readthedocs.yaml`
    - https://github.com/ORNL/intersect-architecture/blob/main/.readthedocs.yaml

###  RTD CI Checker

 3. Each pull-request has a RTD check, which builds/renders the
    PR as it would look online.

    ![RTD CI details](../images/rtd-admin-setup-screencap1.png)
