sigio.mitigations
=================

Apply vulnerability mitigations in a consistent manner

Requirements
------------

None

Role Variables
--------------

Every mitigation defaults to 'present', but each one can be disabled/removed
by setting the variable sigio_mitigations_NAME to 'absent'

Next update will have one mitigation that defaults to off, which is preventing
any module loading after boot. Since this will have serious impact on systems
this will need to be manually enabled.

Dependencies
------------

None

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: sigio.mitigations }

License
-------

CC-BY-SA-4.0 International

Author Information
------------------

Created by Mark Janssen for Sig-I/O Automatisering customers

Source repo: https://git.sig-io.nl/sigio/mitigations
Mirror: https://github.com/sigio/mitigations/
