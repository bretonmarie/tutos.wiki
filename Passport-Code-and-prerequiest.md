How to Passport

* 	Installer maven / git
* 	Se créer un compte http://vinduspassportdsy.ux.dsone.3ds.com/dashboard/projects
* 	Depuis git cloner http://vinduspassportdsy.ux.dsone.3ds.com/passport/iamV2.git 
* 	modifier le fichier de config maven  en mettant son trig
* 	copier le répetoire zip dans dans <rep passport>\iam-proto-webapp\resources\<trigram>  en renommant avec son trigramme

* modifier src\main\resources\dspassport_general.properties et src\main\resources\database.properties (changer les liens sql et les trig
* )
* télécharger xampp ou wamp si pas déjà fait
* * dans la BDD créer 2 BDD pour les présentes dans database.properties
* * dans la BDD créer les 3 utilisateurs (all privilège)
* * * database.username=iam
* * * database.password=Passport1
* * * database.username.admin=iam_admin
* * * database.password.admin=Passport1
* * * database.cas.username=cas
* * * database.cas.password=Passport1
* Modifier la conf apache httpdSSL.conf

* Demander les certificats <Mamadou.DIALLO@3ds.com> via https://vdevpassportdsy.dsy.ds/GenCert/create
* Tester en locale le code :
* Se mettre dans le dossier où il y a le code
* mvn -Pdev -DskipTests clean install
* installer tomcat
* _Copier E:\E56\CodePassport\iam-proto-webapp\target\ROOT.war dans le repertoire tomcat webapp (faire un script)_ ou modifier conf tommee pour faire un redirect
* Copier le server.xml dans les conf de tomee et  setenv.sh et setenv.bat dans le bin
* Copier le jar du driver dans tomee
* Mettre dans lib le mysql connector


* https://lw5e562dsy.dsone.3ds.com/3DPassport
