# Setup

1. Launch three Ubuntu 24.04 EC2 instances: dev server, jenkins-master and jenkins-slave. Original instance type: c7i-flex.large.
2. On the development server use the Barista Cafe source already downloaded to `/root/2137_barista_cafe`. Place the supplied files in that directory. Keep `index.html` at the root. Configure Git identity if required; commit and push to `master`.
3. Install Jenkins, Java 21, Git and Docker on master following ORIGINAL-PRACTICAL.txt. Install Java 21, Git and Docker on slave. Configure an online Jenkins SSH agent with label `slave`, using verified host keys and credentials. Both nodes need available executors and Docker access.
4. For the lab, prefer Docker access via a dedicated trusted build user rather than unrestricted passwordless sudo. If using Docker group access, remove `sudo` from the build commands. Docker access is root-equivalent. Do not upload credentials.
5. Configure GitHub push webhook to `http://<jenkins-public-ip>:8080/github-webhook/` (lab only; use HTTPS and authenticated webhook in production). Restrict SSH and web access as appropriate, while allowing webhook delivery.
6. Create Freestyle job: Git repository URL, branch `*/master`, GitHub hook trigger for GITScm polling, restrict to `built-in`. Add Execute shell with the three commands in README or `bash deploy.sh`. Build manually and verify port 5000.
7. Change index.html, commit and push. Verify automatic deployment on the built-in node.
8. Disable Freestyle before enabling Multi-configuration to prevent conflicts. Install Matrix Project plugin if necessary. Create Multi-configuration job with same Git and webhook settings. In Configuration Matrix select built-in and slave individually. Use the same Execute shell. Build manually. Verify both nodes.
9. Change index.html again and push to master. Verify both configuration builds and websites. Record `sudo docker ps`, `sudo docker images`, successful webhook delivery and screenshots.

The original practical is retained as a reference, including its broad sudoers rule, which is not recommended. Its Freestyle job runs on built-in, not slave. Installation URLs and actual infrastructure have not been tested here.
