

|-- README.md
|-- ansible
|   |-- ansible-key.pem
|   |-- ansible.cfg
|   |-- fixed-key.pem
|   |-- inventory
|   |-- playbook.yml
|   |-- templates
|   |   |-- tomcat-users.xml.j2
|   |   `-- tomcat.service.j2
|   |-- terraform-ec2-key
|   |-- terraform-ec2-key.pub
|   `-- test.sh
|-- java-app
|   |-- pom.xml
|   |-- src
|   |   `-- main
|   |       |-- java
|   |       |   `-- com
|   |       |       `-- example
|   |       |           |-- HelloServlet.java
|   |       |           `-- InfoServlet.java
|   |       `-- webapp
|   |           |-- WEB-INF
|   |           |   `-- web.xml
|   |           `-- index.html
|   `-- target
|       |-- classes
|       |   `-- com
|       |       `-- example
|       |           |-- HelloServlet.class
|       |           `-- InfoServlet.class
|       |-- generated-sources
|       |   `-- annotations
|       |-- maven-archiver
|       |   `-- pom.properties
|       |-- maven-status
|       |   `-- maven-compiler-plugin
|       |       `-- compile
|       |           `-- default-compile
|       |               |-- createdFiles.lst
|       |               `-- inputFiles.lst
|       |-- sample-webapp
|       |   |-- META-INF
|       |   |-- WEB-INF
|       |   |   |-- classes
|       |   |   |   `-- com
|       |   |   |       `-- example
|       |   |   |           |-- HelloServlet.class
|       |   |   |           `-- InfoServlet.class
|       |   |   `-- web.xml
|       |   `-- index.html
|       `-- sample-webapp.war
`-- terraform
    |-- kk.pem
    |-- main.tf
    |-- terraform.tfstate
    `-- terraform.tfstate.backup


$ docker run --rm -it \
  -v "/$(pwd -W):/ansible" \
  -w //ansible \
  -e ANSIBLE_HOST_KEY_CHECKING=False \
  cytopia/ansible:latest-tools \
  sh -c "cp ansible-key.pem /tmp/key.pem && chmod 600 /tmp/key.pem && ansible-playbook -i inventory playbook.yml --private-key=/tmp/key.pem"


