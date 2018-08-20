# Migrating Binary Files

## Bypass Fedora authentication by changing the authentication provider in 
/etc/fcrepo/repository.json

change:
{ "classname" : "org.fcrepo.auth.common.ServletContainerAuthenticationProvider" }

to:
{ "classname" : "org.fcrepo.auth.common.BypassSecurityServletAuthenticationProvider" }

***

## Turn off Tomcat authentication by commenting out the security constraint in
/var/lib/tomcat/webapps/SStestFedora/WEB-INF/web.xml

        <!-- Uncomment section below to enable Basic-Authentication -->
        <!--
        <security-constraint>
                <web-resource-collection>
                        <web-resource-name>Fedora4</web-resource-name>
                        <url-pattern>/*</url-pattern>
                        <http-method>DELETE</http-method>
                        <http-method>PUT</http-method>
                        <http-method>HEAD</http-method>
                        <http-method>OPTIONS</http-method>
                        <http-method>PATCH</http-method>
                        <http-method>GET</http-method>
                        <http-method>POST</http-method>
                </web-resource-collection>
                <auth-constraint>
                        <role-name>fedoraUser</role-name>
                        <role-name>fedoraAdmin</role-name>
                </auth-constraint>
                <user-data-constraint>
                        <transport-guarantee>NONE</transport-guarantee>
                </user-data-constraint>
        </security-constraint>

        <login-config>
                <auth-method>BASIC</auth-method>
                <realm-name>fcrepo</realm-name>
        </login-config> -->

***

## Alter Database Collation (needs to be done before loading database)

> ALTER DATABASE ssfedoratest CHARACTER SET utf8 COLLATE utf8_bin;

### Make sure collation is correct

> SELECT CONCAT('ALTER TABLE ', table_name, ' CHARACTER SET utf8 COLLATE utf8_bin;') FROM information_schema.TABLES AS T, information_schema.`COLLATION_CHARACTER_SET_APPLICABILITY` AS C WHERE C.collation_name = T.table_collation AND T.table_schema = 'ssfedoratest' AND ( C.CHARACTER_SET_NAME != 'utf8' OR C.COLLATION_NAME != 'utf8_bin' ) INTO OUTFILE '/tmp/alter-tables-collation.sql';

> SELECT default_collation_name
FROM information_schema.schemata S
WHERE schema_name = (SELECT DATABASE()
FROM DUAL);
