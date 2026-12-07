Enhanced Security Requirements for Protecting Controlled Unclassified Information (NIST 800-172)
=========

Ansible Role for Enhanced Security Requirements for Protecting Controlled Unclassified Information (NIST 800-172)  
  
Profile Description:  
From NIST 800-172, Section 1.1:  
This publication provides federal agencies with a set of recommended enhanced  
security requirements for protecting the confidentiality, integrity, and  
availability of CUI when such information is associated with a critical  
program or high value asset. The enhanced security requirements are designed  
to provide additional protection for CUI in nonfederal systems and  
organizations from the advanced persistent threat (APT) by promoting  
penetration-resistant architecture, damage-limiting operations, and cyber  
resiliency.  
The enhanced security requirements are implemented in addition to the  
security requirements in NIST SP 800-171, since those requirements are not  
designed to address the APT. This profile extends the cui profile (NIST  
SP 800-171) with the NIST SP 800-172 enhanced security requirements, for  
securing Controlled Unclassified Information (CUI) associated with a  
critical program or high value asset.

The tasks that are used in this role are generated using OpenSCAP.
See the OpenSCAP project for more details on Ansible playbook generation at [https://github.com/OpenSCAP/openscap](https://github.com/OpenSCAP/openscap)

To submit a fix or enhancement for an Ansible task that is failing or missing in this role,
see the ComplianceAsCode project at [https://github.com/ComplianceAsCode/content](https://github.com/ComplianceAsCode/content)

Requirements
------------

- Ansible version 2.16 or higher

Role Variables
--------------

To customize the role to your liking, check out the [list of variables](defaults/main.yml).

Dependencies
------------

N/A

Example Role Usage
----------------

Run `ansible-galaxy install RedHatOfficial.rhel9_cui_enhanced` to
download and install the role. Then, you can use the following playbook snippet to run the Ansible role:

    - hosts: all
      roles:
         - { role: RedHatOfficial.rhel9_cui_enhanced }

Next, check the playbook using (on the localhost) the following example:

    ansible-playbook -i "localhost," -c local --check playbook.yml

To deploy it, use (this may change configuration of your local machine!):

    ansible-playbook -i "localhost," -c local playbook.yml

License
-------

BSD-3-Clause

Author Information
------------------

This Ansible remediation role has been generated from the body of security
policies developed by the ComplianceAsCode project. Please see
[https://github.com/complianceascode/content/blob/master/Contributors.md](https://github.com/complianceascode/content/blob/master/Contributors.md)
for an updated list of authors and contributors.
