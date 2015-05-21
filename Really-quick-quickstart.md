# Really Quick Quickstart guide

This is meant for spinning up a Jenkins instance really fast.  This is great for demo purposes.

```bash
mkdir ~/jervis_jenkins_test
cd ~/jervis_jenkins_test
curl -sLo provision_jenkins.sh 'https://raw.githubusercontent.com/samrocketman/home/master/bin/provision_jenkins.sh'
chmod 755 provision_jenkins.sh
./provision_jenkins.sh
./provision_jenkins.sh install-plugins cloudbees-folder job-dsl view-job-filters postbuildscript clamav docker-plugin dropdown-viewstabbar-plugin embeddable-build-status
./provision_jenkins.sh restart
echo 'Visit http://localhost:8080/'
```