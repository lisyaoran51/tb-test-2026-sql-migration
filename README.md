https://github.com/dicksonmulli/liquibase-with-springboot

mvn clean package liquibase:update -DskipTests -f notify-pom.xml
mvn clean package liquibase:rollback -Dliquibase.rollbackCount=1 -DskipTests

mvn clean package liquibase:rollback -Dliquibase.rollbackCount=1 -DskipTests -f notify-pom.xml

mvn clean package liquibase:update -DskipTests -f notify-pom.xml -Dspring.config.location=src/main/resource/application-notify.yml