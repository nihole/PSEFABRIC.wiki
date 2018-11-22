At this stage, we have created all the configuration files corresponding to the PSEFABIRIC configuration change.

Now we have to implement this to our real network.

Actually, this is not a task of this project to provide tools for this layer.

Different methods may be used here:

* python/perl/... scripts
* Ansible/puppet
* cisco UCSD
* ...

We used python/Perl scripts in our projects (see p001 for example).

A few general notices about the process.

* Full automation:
  * Automatically upload the data received from Layer 5 of DMDFM to the Control Planes (CP) of Managed Objects (MO)
* Partial automation
  * We may use configuration files saved on the disc. For example, we may want to verify them before uploading and after that use some scripts to upload configuration to CP of MOs.
* Manual
  * Copy & Paste the configuration to the CP of MOs.

We may also use some additional methods of automation like Ansible, puppet, cisco UCSD, ...