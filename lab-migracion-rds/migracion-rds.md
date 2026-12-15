> Los recursos y credenciales de este laboratorio fueron temporales y ya no existen.

## Como se verá la arquitectura al finalizar el lab
![Arquitectura al finalizar el lab](images/IMG-1.png)




## Task 1: Creating an RDS instance
- En amazon AWS ir a Aurora and RDS
- Click en "Create database"
- Seguir lo siguientes pasos:
	- - In the **Engine options** section, for **Engine type**, choose **MariaDB**.
    
	- **Engine version : 10.6.25** (_Do not use default or any other version_)
	    
	- For **Templates**, choose **Dev/Test**.
	    
	- In the **Settings** section, configure the following options:
	    
	    - **DB instance identifier**: Enter `CafeDatabase`.
	        
	    - **Master username**: Enter `admin`.
	        
	    - **Master password** and **Confirm master password**: Enter `<contraseña del laboratorio>`.
	        
	        - You must use this precise password.
	            
	        - **Tip**: Copy and paste the password to set it.
	            
	- In the **Instance configuration** section, for **DB instance class**, choose **Burstable classes (includes t classes)**, and then choose **db.t3.micro**.
	    
	- In the **Storage** section, configure the following options:
	    
	    - **Storage type**: Choose **General Purpose SSD(gp2)**.
	        
	    - **Allocated storage**: Enter `20` GiB.
	        
	- For **Availability & durability**, choose **Do not create a standby instance**.
	    
	- In the **Connectivity** section, configure the following options:
	    
	    - **Virtual private cloud (VPC)**: Choose **Lab VPC**.
	        
	    - **DB subnet group**: Choose **lab-db-subnet-group**.
	        
	    - **Public access**: Choose **No**.
	        
	    - **Existing VPC security group**: Choose **dbSG**, and clear the **default** security group.
	        
	    - **Availability Zone**: Choose the first Availability Zone in the list, which ends in **a**. For example, if the Region is us-east-1, choose **us-east-1a**.
	        
	    - **Database port**: Keep the default TCP port of **3306**.
	        
	- In the **Monitoring** section, clear **Enable Enhanced Monitoring**. Enhanced monitoring is not supported in the lab environment.
	    
	- Choose **Create database**.
### Resultado de la Instancia de Base de Datos creada.

![Resultado de la Instancia](images/IMG-2.png)


## Task 2: Analyzing the existing café application deployment

In this task, you connect to the existing EC2 instance that runs the current café application.

In this task, you connect to the existing EC2 instance that runs the current café application.

5. Browse to the Amazon EC2 console, and choose **Instances**.
    
    Notice the running instance named **CafeServer**. This EC2 instance was created when you started the lab.
    
6. To test the café application, in the following URL, replace with the actual IPv4 public IP address of the **CafeServer** instance:
    

`http://<public-ip-address>/cafe`

7. Open a browser tab and enter your revised URL.
    
8. To test placing an order, go to the **Menu** page.
    
9. Change the quantity for at least one menu item to at least **1**, and choose **Submit Order**.
    
    An **Order Confirmation** page should display, which indicates that the café website is working as intended.
    
7. Choose **Order History**.
	The page shows that many orders were placed. The current database contains past customer orders that you will migrate to a database that is hosted on Amazon RDS.

	Next, you connect to the EC2 instance by using AWS Systems Manager to access a terminal session in the browser.
	
8. In the Amazon EC2 console, in the left navigation pane, choose **Instances**, and then choose the **CafeServer** EC2 instance.
    
9. To open the **Connect to instance** menu, choose **Connect**.
    
10. Choose **Session Manager**.
    
11. Choose **Connect**.
    
    You should now have a new browser tab open with a terminal session that is connected to the EC2 instance.
    
12. At the prompt, enter the following commands:
    
    bash
    sudo su
    su ec2-user
    whoami
    cd /home/ec2-user/
    
    **Analysis**: The first command gives you a bash shell. The second command switches your session to use the root user account on the EC2 instance. The third command switches you to use the ec2-user account. The fourth command should return output that confirms that you are connected as the ec2-user. The last command switches your terminal to the home directory of the ec2-user.
    
![IMG-20260316005422319.png](images/IMG-3.png)


**Note**: The Systems Manager agent (ssm agent) is installed by default on all Amazon Linux 2 instances (and some other operating system types). When you started the lab and the EC2 instance was created, the user data specified that the ssm agent service should be started on the instance. Also, an AWS Identity and Access Management (IAM) role that includes an IAM policy named AmazonSSMManagedInstanceCore was attached to the EC2 instance. These two actions made the instance accessible through the Systems Manager Session Manager.


# New business requirement: Exporting data from the old database and establishing a connection to the new database (challenge 2)

## Task 3: Working with the database on the EC2 instance

In this task, you observe details about the MariaDB database that runs on the EC2 instance. You then export the existing order history data from the database by using the mysqldump utility.

16. To observe details of the database that runs on the EC2 instance, in the terminal, run the following commands:

		service mariadb status
		mysql --version
	
17. On the AWS Management Console, in the search box, enter and choose `Secrets Manager` to open the AWS Secrets Manager console.
18. In the left navigation pane, choose **Secrets**.
19. Choose the **/cafe/dbPassword** secret.
20. In the **Secret value** section, choose **Retrieve secret value**, and copy the **Value** to your clipboard.
    
    You use this value in a moment.
    
21. To connect to the database that is running on the EC2 instance, in the browser tab with the bash terminal, run the following command:
    
	    mysql -u root -p
22. When prompted for the database password, paste the **dbPassword** parameter value that you copied a moment ago.

23.  To observe the data in the existing database, run the following commands:

		show databases;
		
		use cafe_db;
		
		show tables;
		
		select * from `order`;
24. To show the order line items, run the following command:

		select * from `order_item`;
25. To exit the SQL client, enter the following command:
	`exit`;
26.  To capture existing data in a file by using the mysqldump utility, run the following command:
	      mysqldump --databases cafe_db -u root -p > CafeDbDump.sql
27. When prompted for the database password, paste the **dbPassword** value from the Secrets Manager secrets.
    
28. To confirm that mysqldump succeeded, run the `ls` command in the terminal.
	![IMG-20260316005527078.png](images/IMG-4.png)

29. To see the contents of the file, run the cat CafeDbDump.sql command.

	![IMG-20260316005549050.png](images/IMG-5.png)


## Task 4: Working with the RDS database

34. Establish a network connection from the terminal running on the EC2 instance to the new RDS instance.
	- Go to RDS Instance
	- Go to Security group rules
	- Click on Security Groups
	- This will redirect you to "Security Groups"
	- Click on the Security Group
	- Click Edit Inbound rules
	- Add rule
	- Type "MYSQL/Aurora" , Source "Custom" and enter the same security group as the EC2 Instance Security Group in the source field.
	- Click on Save rules
	- ![IMG-20260316005759328.png](images/IMG-9.png)
	- Verify with nmap if the port is opened 
		- `nmap -Pn <rds-end-point>`
		- ![IMG-20260316005815282.png](images/IMG-10.png)
35. Now that the 3306/tcp port is open, establish a network connection from the terminal running on the EC instance to the new RDS instance with:
	- `mysql -u admin -p --host <rds-endpoint>`
	- Enter the Master password you used to create the RDS Instance
	- ![IMG 7](images/IMG-7.png)

# New business requirement: Importing data and connecting the application to the new database (challenge 3)

## Task 5: Importing the data into the RDS database instance

37. To import the data that you exported in task 3 to the RDS database instance, in the following command, replace  with the actual endpoint, and run your adjusted command.
		`mysql -u admin -p --host <rds-endpoint> < CafeDbDump.sql`
38. At the password prompt, enter the password for the RDS instance. 
39. To confirm that the data was imported and connect to the RDS database, run the following command:
    
	    mysql -u admin -p --host <rds-endpoint>
40. At the password prompt, enter the password for the RDS instance.

41. To confirm that the data was imported, run the following commands:
		show databases;
		use cafe_db;
		show tables;
		select * from `order`;
		![IMG-8](images/IMG-8.png)
42. Use `exit`; 

## Task 6: Connecting the café application to the new database

43. Go to secrets manager
	 - Select `/cafe/dbPassword`
		 - Edit and update the /cafe/dbPassword to the password used to create the RDS Instance
	 - Select `/cafe/User`
		 - Edit and Update /cafe/User to admin
	- Select `cafe/dbURL`
		 - Edit and update the dbURL to the new RDS endpoint 
44.  To confirm that your web application now uses the new database and to stop the database that's still running on the EC2 instance, in the terminal, run the following command:
		`sudo service mariadb stop`
45.  Load the `http://<public-ip>/cafe/menu.php` page, and confirm that the application still works by placing an order.
    
46. Choose **Order History**.
    
    Your latest order and all the other previous orders should be there. These orders are the data that you migrated to the new database.

## Conclusion

Congratulations! you have successfully completed the following:

- Created an RDS database instance
    
- Exported data from a MariaDB database by using mysqldump
    
- Connected a SQL client to an RDS database.
    
- Migrated data from a MariaDB database that runs on an EC2 instance to an RDS database instance
    
- Configured a web application to use the new RDS database instance for data storage

