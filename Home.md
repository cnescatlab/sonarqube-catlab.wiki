# CNES LEQUAL SonarQube Image

Wiki of the pre-configured SonarQube image of CNES LEQUAL.

## List of scripted integration tests

1. Up
    * file: up.bash
    * purpose: test if the SonarQube server is UP
1. Admin password
    * file: eus_admin.bash
    * purpose: check that no one can log in as admin with the default password (namely "admin")

## Useful notes

* With SonarQube 7, environment variables names start with `SONARQUBE_` but with SonarQube 8, they apparently start with `SONAR_`.
