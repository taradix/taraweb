TaraWeb
=======

.. image:: https://github.com/taradix/taraweb/actions/workflows/test.yml/badge.svg
   :target: https://github.com/taradix/taraweb/actions/workflows/test.yml
   :alt: Test

The taram.ca website.

taramux passes TLS for ``taram.ca`` through to this project's nginx, on its
PROXY protocol port 8443, so the site holds its own certificate.

Setup
-----

Copy ``.env.example`` to ``.env`` and fill in the values:

.. code-block:: text

    cp .env.example .env

Issue the first certificate, as described in `taracert
<https://github.com/taradix/taracert#first-certificate>`_.

Deploy:

.. code-block:: text

    make deploy

A push to main deploys to bender, with the ``bender`` GitHub environment's
``SSH_HOST``, ``SSH_USER``, ``SSH_PRIVATE_KEY`` and ``SSH_PORT`` secrets.

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 25 10 15 50

   * - Variable
     - Required
     - Default
     - Purpose
   * - ``SERVER_HOSTNAME``
     - yes
     - —
     - Public hostname, also the certificate CN
   * - ``IPV4_NETWORK``
     - no
     - ``172.22.1``
     - Docker subnet; must not conflict with other projects
   * - ``NGINX_TRUSTED_PROXIES``
     - no
     - —
     - Proxies that send the PROXY protocol header to port 8443
   * - ``CERT_RELOAD_INTERVAL``
     - no
     - ``300``
     - Seconds between nginx's checks for a renewed certificate

Development
-----------

.. code-block:: sh

   cd frontend
   npm install
   npm run dev


Contributing
------------

See `how to contribute <https://github.com/taradix/.github/blob/main/docs/CONTRIBUTING.md>`_.
