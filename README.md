https://github.com/dicksonmulli/liquibase-with-springboot

$env:JAVA_HOME="C:\Program Files\Zulu\zulu-17";mvn clean package liquibase:update "-DskipTests" "-fweb-api-pom-local.xml" "-Dspring.config.location=src/main/resources/application-web-api.yml"


mvn clean package liquibase:update -DskipTests -f notify-pom.xml
mvn clean package liquibase:rollback -Dliquibase.rollbackCount=1 -DskipTests

mvn clean package liquibase:rollback -Dliquibase.rollbackCount=1 -DskipTests -f notify-pom.xml

mvn clean package liquibase:update -DskipTests -f notify-pom.xml -Dspring.config.location=src/main/resource/application-notify.yml
mvn clean package liquibase:update -DskipTests -f notify-pom-local.xml -Dspring.config.location=src/main/resource/application-notify.yml

mvn clean package liquibase:update -DskipTests -f user-pom.xml -Dspring.config.location=src/main/resource/application-user.yml
mvn clean package liquibase:update -DskipTests -f card-pom.xml -Dspring.config.location=src/main/resource/application-card.yml
mvn clean package liquibase:update -DskipTests -f agency-pom.xml -Dspring.config.location=src/main/resource/application-agency.yml

# card
mvn clean package liquibase:update -DskipTests -f card-pom.xml -Dspring.config.location=src/main/resource/application-card.yml
mvn clean package liquibase:update -DskipTests -f card-pom-local.xml -Dspring.config.location=src/main/resource/application-card.yml

# agency
mvn clean package liquibase:update -DskipTests -f agency-pom-local.xml -Dspring.config.location=src/main/resource/application-agency.yml
mvn clean package liquibase:update -DskipTests -f agency-pom.xml -Dspring.config.location=src/main/resource/application-agency.yml

# user
mvn clean package liquibase:update -DskipTests -f user-pom-local.xml -Dspring.config.location=src/main/resource/application-user.yml
mvn clean package liquibase:update -DskipTests -f user-pom.xml -Dspring.config.location=src/main/resource/application-user.yml

# order
mvn clean package liquibase:update -DskipTests -f order-pom.xml -Dspring.config.location=src/main/resource/application-order.yml
mvn clean package liquibase:update -DskipTests -f order-pom-local.xml -Dspring.config.location=src/main/resource/application-order.yml

# xxl
mvn clean package liquibase:update -DskipTests -f xxl-pom-local.xml -Dspring.config.location=src/main/resource/application-xxl.yml
mvn clean package liquibase:update -DskipTests -f xxl-pom.xml -Dspring.config.location=src/main/resource/application-xxl.yml

# management
mvn clean package liquibase:update -DskipTests -f management-pom-local.xml -Dspring.config.location=src/main/resource/application-management.yml
mvn clean package liquibase:update -DskipTests -f management-pom.xml -Dspring.config.location=src/main/resource/application-management.yml


mvn clean package liquibase:rollback -Dliquibase.rollbackCount=1 -DskipTests -f order-pom.xml
mvn clean package liquibase:rollback -Dliquibase.rollbackCount=1 -DskipTests -f user-pom.xml


mvn clean package liquibase:update -DskipTests -f agency-pom-local.xml -Dspring.config.location=src/main/resource/application-agency.yml
mvn clean package liquibase:update -DskipTests -f agency-pom.xml -Dspring.config.location=src/main/resource/application-agency.yml

liquibase --driver=com.mysql.cj.jdbc.Driver --changeLogFile=./structure.xml --url="jdbc:mysql://127.0.0.1:3311/linkpay_notify" --username=root --password=123456 generateChangeLog



mvn clean package liquibase:update -DskipTests -Dliquibase.toTag=1  -f order-pom.xml -Dspring.config.location=src/main/resource/application-order.yml


mvn clean package liquibase:update -DskipTests -f seata-pom.xml -Dspring.config.location=src/main/resource/application-seata.yml