## Domain Controller

> Le domaine contrôler nous permet de gérer l'ensemble des utilisateurs et workstation ainsi que les serveurs windows.

### Active Directory
Étant donné le besoin d'une base de données qui centralise les informations sur les utilisateurs et les ressources du domaine, nous avons mis en place un Active Directory. Les utilisateurs de l'AD sont créés et groupés grâce à l'utilisation d'un script comme celui-ci dessous.


```ps1
#Store the data from usersBox.csv in the $ADUsers variable
$ADUsers = Import-csv C:\Users\Administrator\Desktop\usersBox.csv


foreach ($User in $ADUsers)
{
	#Read user data from each field in each row and assign the data to a variable as below
		
	$Username 	= $User.username
	$Password 	= $User.password
	$Firstname 	= $User.firstname
	$Lastname 	= $User.lastname
    $OU = 'OU=Users,OU=Company,DC=boxofknowledgeFR,DC=local'

    $email      = $User.email
    $streetaddress = $User.streetaddress
    $city       = $User.city
    $zipcode    = $User.zipcode
    $state      = $User.state
    $country    = $User.country
    $telephone  = $User.telephone
    $jobtitle   = $User.jobtitle
    $company    = $User.company
    $department = $User.department
    $Password = $User.Password


	#Check to see if the user already exists in AD
	if (Get-ADUser -F {SamAccountName -eq $Username})
	{
		 #If user does exist, give a warning
		 Write-Warning "A user account with username $Username already exist in Active Directory."
	}
	else
	{
		#User does not exist then proceed to create the new user account
		
        #Account will be created in the OU provided by the $OU variable read from the CSV file
		New-ADUser `
            -SamAccountName $Username `
            -UserPrincipalName "$Username@boxofknowledgeFR.com" `
            -Name "$Firstname $Lastname" `
            -GivenName $Firstname `
            -Surname $Lastname `
            -Enabled $True `
            -DisplayName "$Lastname, $Firstname" `
            -Path $OU `
            -City $city `
            -Company $company `
            -EmailAddress $email `
            -Department $department `
            -AccountPassword (convertto-securestring $Password -AsPlainText -Force) -ChangePasswordAtLogon $True
            
	}
}
```
En plus de cela, chaque membre créer sera ajouter à un des 6 groupes parmi lesquels on retrouve : ADMINISTRATIF, DIRECTION, INVITES, IT, SECRETARIAT, WEB.

Le compte BoxOfAdmin est un membre du groupe IT de type Domain admin, ceci permet à l'IT d'avoir plus de droit que les autres, mais pas tous sauf le compte BofOfAdmin qui lui en l'occurrence à les droits Administrator. Ce compte est utilisé comme compte commun par tous les IT.

> Ont accès en lecture et écriture à tous les dossiers partagés.

De plus, chaque utilisateur, sauf les invités, possède son home directory.

![homedir](https://github.com/Box-Of-Knowledge/ReseauEntrepriseB/blob/main/Images/homedir.PNG)



> Nous avons utilisé les GPO afin de déployer certaines configurations tels que le serveur NTP à utiliser.

### Replication AD

Les deux DC sont répliquer automatiquement du fait qu'il se trouve dans le même domaine malgré qu'il s'agit de deux sites distant (Canada et France). Nous avons pu réaliser ceci à l'aide du tunnel IPSec qui a permis de relier de réseau des deux sites entre eux de manière sécurisée.

### DNS

Lors de la promotion de notre serveur en tant que Domain Controller, il fait aussi office de serveur DNS interne.

Les machines du domaine sont reprise dans la Forward Zone de ce dernier.

![dns](https://github.com/Box-Of-Knowledge/ReseauEntrepriseB/blob/main/Images/dnsinterne.png)
