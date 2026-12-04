============================
Everpure.Pure1 Release Notes
============================

.. contents:: Topics

v1.6.1
======

Bugfixes
--------

- pure1_simulation - with py-pure-client 1.100.0 every task failed with a message that asked for py-pure-client 1.99.0 or later. The request now goes through the newest Pure1 REST version, is made again through Pure1 REST 1.6 where Pure1 refuses it and the installed py-pure-client has that call, and otherwise fails with a message that says which py-pure-client works.

v1.6.0
======

Minor Changes
-------------

- CI - the certification workflow now builds the collection and runs sanity and ansible-lint against the built artifact.
- README - installation leads with Red Hat Ansible Automation Hub, badges are markdown, links are full URLs and ``pure1_network_interfaces`` is in the module list.
- all modules - new option ``validate_certs``, default ``true``, to switch certificate verification off.
- collection - added ``build_ignore`` to ``galaxy.yml`` so the published tarball holds only user-facing content; ``changelogs/changelog.yaml`` still ships.
- collection - added ``tests/config.yml`` declaring ``python_requires`` of ``>=3.9`` and an ``.ansible-lint`` file with the production profile.
- collection - removed the ``playbooks/roles`` symlink, the empty ``playbooks`` and ``roles`` scaffolding, the stale root ``runtime.yml`` and the empty ``plugins/inventory`` package.
- pure1_alerts - ``state`` accepts ``closing``.
- pure1_alerts - each time of an alert is also returned in milliseconds since the epoch, as ``created_epoch``, ``updated_epoch``, ``notified_epoch`` and ``closed_epoch``.
- pure1_alerts, pure1_drives, pure1_nics, pure1_pods, pure1_ports, pure1_volumes - a warning now tells when the result is empty because Pure1 does not know the array that the task names.
- pure1_info - each entry of ``contracts`` has the new key ``contract_found``, true when Pure1 returned a support contract record for the array.
- pure1_info - each invoice of the ``invoices`` subset has the new key ``currency``.
- pure1_nics - every interface has the new key ``speed_bps``, the speed in bits per second as Pure1 reports it, null when it reports none.
- pure1_pods - every pod returns ``arrays``, the names of all arrays it is on, and ``stretched``.
- pure1_volumes - Add volume Pure1 id (UUID) and full arrays list to returned data
- requirements - ``requirements.txt`` declares ``py-pure-client >= 1.99.0`` and no longer lists ``datetime``.

Deprecated Features
-------------------

- pure1_network_interfaces - the module is deprecated and will be removed in version 2.0.0; use ``pure1_nics`` instead.

Security Fixes
--------------

- all modules - the TLS certificate of Pure1 is now verified for the token request and the API calls.
- all modules - the access token is no longer written to ``oauth21.0token.access_token`` in the directory the play is started from; delete a file left by an earlier run.

Bugfixes
--------

- all modules - ``app_id`` and ``key_file`` are no longer required and fall back to ``PURE1_APP_ID`` and ``PURE1_PRIVATE_KEY_FILE`` as documented.
- all modules - ``password`` falls back to ``PURE1_PRIVATE_KEY_PASSWORD`` and then ``PURE1_PRIVATE_PASSWORD``; unset ``PURE1_PRIVATE_PASSWORD`` where the key is not encrypted.
- all modules - a task started from a directory that cannot be written to no longer fails.
- pure1_alerts - a single quote or a backslash in the array name is now escaped in the filter.
- pure1_alerts - a task that matches no alert now succeeds with an empty ``alert_info`` instead of failing.
- pure1_alerts - an alert without a code, a summary or an array no longer ends the task with a traceback.
- pure1_alerts - an error answer from Pure1 or an error raised by py-pure-client now fails the task with its message instead of a traceback.
- pure1_alerts - the closed time of an alert is returned whenever the alert has one, not only with ``state=closed``.
- pure1_alerts - the documentation describes the returned keys and the examples are valid tasks.
- pure1_array_tags - ``state=present`` with an empty ``tag`` list, or with a key given more than once, no longer reports a change on every run.
- pure1_array_tags - a tag is split at its first colon only, so a value can contain colons; a value an earlier release stored cut is written whole on the next run.
- pure1_array_tags - a tag written as a YAML mapping (``key: value``) or as a list now fails the task with a message that says how to write it, instead of being stored under a mangled key.
- pure1_array_tags - an error raised by py-pure-client now fails the task with a one-line message instead of a traceback.
- pure1_array_tags - check mode reports the change a run would make to an array that already has tags; it always reported no change.
- pure1_array_tags - tag keys are matched whatever their case, as Pure1 matches them, so ``state=absent`` removes a key stored in another case and ``state=present`` leaves one alone when its value is the same.
- pure1_array_tags - the array is found whatever the case of ``name``, and an unknown array fails with a clear message.
- pure1_array_tags - the documentation describes the tag forms, check mode and what is returned.
- pure1_array_tags - the failure message of a tag removal says array instead of volume.
- pure1_array_tags - with ``state=present`` a tag without a key or a value, or two tags whose keys differ only in case, fail the task with a clear message.
- pure1_drives - a named ``array`` without drives now returns ``pure1_drives`` with empty ``drives`` beside the warning instead of no result key.
- pure1_drives - an error answer for a named ``array`` now fails the task instead of ending with the warning that the array has no drives.
- pure1_drives, pure1_nics, pure1_ports, pure1_network_interfaces - an array name with a single quote is now matched literally instead of being refused by Pure1.
- pure1_drives, pure1_nics, pure1_ports, pure1_network_interfaces - an error answer from Pure1 or an error raised by py-pure-client now fails the task with its message instead of a traceback.
- pure1_drives, pure1_nics, pure1_ports, pure1_network_interfaces - an object that Pure1 returns without a name or an array is left out with a warning, and a missing optional value is null, instead of a traceback.
- pure1_drives, pure1_nics, pure1_ports, pure1_network_interfaces - the examples are valid tasks and the return documentation describes the result.
- pure1_info - ``reporting_status`` of the ``environmental`` subset is the status string for every appliance; it was an empty dictionary for an appliance that is ready for assessment.
- pure1_info - a failed tag call in the ``appliances`` subset now gives a warning that names the array and the status.
- pure1_info - a record that Pure1 returns without one of its values gives null for it instead of a traceback, in the ``minimum``, ``appliances``, ``subscriptions``, ``contracts`` and ``environmental`` subsets.
- pure1_info - a support contract record without a date no longer shows the date of the previous array.
- pure1_info - an answer whose page carries more items than the total Pure1 reports is read whole instead of being cut at that total.
- pure1_info - an array, subscription, license, license resource or invoice that Pure1 returns without its name or number, and a tag without its key, is now left out with a warning instead of a traceback; a tag without a value has a null value.
- pure1_info - an error raised by py-pure-client now fails the task with one line that names the subset instead of a traceback.
- pure1_info - contract and invoice dates are given in UTC; on a host west of UTC they were one day early.
- pure1_info - the documentation says what the ``minimum`` subset returns, the examples are valid tasks and every return key is documented, with units where they apply.
- pure1_info - the message for an invalid ``gather_subset`` value is corrected.
- pure1_network_interfaces - the spelling of the failure message for an array without interfaces is corrected.
- pure1_pods - a pod that Pure1 returns without a name or an array is left out with a warning, and a source without a name is no source, instead of a traceback.
- pure1_pods, pure1_volumes - an array name with a single quote is now matched literally instead of being refused by Pure1.
- pure1_pods, pure1_volumes - an error answer from Pure1 or an error raised by py-pure-client now fails the task with its message instead of a traceback.
- pure1_pods, pure1_volumes - the examples are valid tasks and the return documentation describes every returned key.
- pure1_volumes - An array name containing a single quote no longer breaks the filter.
- pure1_volumes - Fixed a failure for a volume on an array that has no FQDN.
- pure1_volumes - a value that Pure1 does not send is null instead of a traceback, and a volume without a serial number is left out with a warning.
- pure1_volumes - with ``array`` set, ``array`` of a volume in a stretched pod is the requested array instead of the first array Pure1 lists.

New Modules
-----------

- everpure.pure1.pure1_arrays - Collect the arrays of the organization from Pure1
- everpure.pure1.pure1_audits - Collect audit records from Pure1
- everpure.pure1.pure1_buckets - Collect object store accounts and their buckets from Pure1
- everpure.pure1.pure1_controllers - Collect array controllers information from Pure1
- everpure.pure1.pure1_cves - Collect CVEs and the arrays they affect from Pure1
- everpure.pure1.pure1_file_systems - Collect file systems information from Pure1
- everpure.pure1.pure1_fleets - Collect fleets and their members from Pure1
- everpure.pure1.pure1_hardware - Collect the hardware components of arrays from Pure1
- everpure.pure1.pure1_metrics - Collect metric data of arrays and their objects from Pure1
- everpure.pure1.pure1_pgroup_snapshots - Collect replicated protection group snapshots from Pure1
- everpure.pure1.pure1_recommendations - Collect the recommendations of Pure1
- everpure.pure1.pure1_replica_links - Collect replica links and replication targets from Pure1
- everpure.pure1.pure1_security - Collect the security assessment of arrays from Pure1
- everpure.pure1.pure1_simulation - Collect the projected load and capacity of arrays from Pure1
- everpure.pure1.pure1_topology_groups - Collect the topology groups of fleets from Pure1
- everpure.pure1.pure1_volume_metrics - Collect volume metrics from Pure1

v1.5.1
======

Bugfixes
--------

- all modules - a failure to create the Pure1 client or to reach Pure1 now reports its cause instead of a generic message.
- all modules - the missing library message now names only ``py-pure-client``.
- pure1_array_tags - Fix creating and updating tags with py-pure-client 1.70.0 and later.
- pure1_array_tags - Include the Pure1 error context in failure messages.
- pure1_array_tags - Report an unknown array name with the Pure1 error message instead of a traceback.
- pure1_info - A 403 answer returns that subset empty with a warning.
- pure1_info - An API error now fails with the API message instead of a traceback.
- pure1_info - Fixed ``AttributeError`` on ``get_array_tags`` in the ``appliances`` and ``all`` subsets.
- pure1_info - Fixed bandwidth values of the ``appliances`` subset, which were 100 times too small.
- pure1_info - Fixed the ``appliances`` subset failing for arrays with tags, an unknown operating system or a failed metric call.
- pure1_info - Fixed the ``invoices`` subset failing on invoices with unset fields or line components.
- pure1_info - Fixed the ``subscriptions`` subset failing for organizations with a subscription license.
- pure1_info - License ``location`` now comes from the license site address and ``energy_usage`` is always null.
- pure1_info - Subscription ``org_name`` and invoice ``date`` and ``end_user_name`` are no longer always null.
- pure1_pods - A stretched pod is now listed under each of its arrays, or only under the requested array when ``array`` is set.

v1.5.0
======

Minor Changes
-------------

- Add a pytest-based unit-test suite covering all modules, wired into CI with coverage reporting.

Bugfixes
--------

- pure1_array_tags - Fix tag create/update failure handling, which raised an internal TypeError instead of returning a clean error message.
- pure1_info - Fix subscription license resource details being collected against the wrong object.
- pure1_info - Fix the ``invoices`` gather_subset, which could not be collected due to several coding errors.

New Modules
-----------

- everpure.pure1.pure1_drives - Collect array drives information from Pure1

v1.4.0
======

Minor Changes
-------------

- pure1_info - Added invoices subset

v1.3.0
======

Minor Changes
-------------

- Fized issue with use of environmental variables for key, key file and password
- password parameter is now optional, to allow for unprotected key files
- pure1_info.py - Added more subscrition detail

New Modules
-----------

- everpure.pure1.pure1_nics - Collect network interface information from Pure1
- everpure.pure1.pure1_pods - Collect FlashArray pod information from Pure1
- everpure.pure1.pure1_ports - Collect FlashArray port information from Pure1
- everpure.pure1.pure1_volumes - Collect volumes information from Pure1

v1.2.0
======

Minor Changes
-------------

- pure1_info - Add environmental subset for ESG data and platform insights

v1.1.0
======

Minor Changes
-------------

- All - Update documentation to use FQCNs
- pure1_info - Add array performance data and load (FA only). Add support contract status.

New Modules
-----------

- everpure.pure1.pure1_alerts - Collect array alerts from Pure1 based on severity
- everpure.pure1.pure1_network_interfaces - Collect array netowrk interface details from Pure1

v1.0.0
======

Major Changes
-------------

- pure1_array_tags - New module to manage Pure1 array tags
- pure1_info - New module for gathering Pure1 information
