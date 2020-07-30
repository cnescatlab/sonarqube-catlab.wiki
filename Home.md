# CNES LEQUAL SonarQube Image

Wiki of the pre-configured SonarQube image of CNES LEQUAL.

## List of scripted integration tests

1. Up
    * file: up.bash
    * purpose: test if the SonarQube server is UP
1. Admin password
    * file: eus_admin.bash
    * purpose: check that no one can log in as admin with the default password (namely "admin")
1. Plugin check
    * file: check_plugins.bash
    * purpose: check that the plugins listed in the README are installed on the server
1. Quality Gate check
    * file: check_qg.bash
    * purpose: check that the CNES Quality Gate is available on the server and is set as default
1. Quality Profiles check
    * file: check_qp.bash
    * purpose: check that all CNES Quality Profiles are available on the server

## Useful notes

* With SonarQube 7, environment variables names start with `SONARQUBE_` but with SonarQube 8, they apparently start with `SONAR_`.
