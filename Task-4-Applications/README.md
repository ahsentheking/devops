# Task 4 - Applications

## 1. Objective
Deploy MySQL as a Stateful application and phpMyAdmin as a Deployment in Kubernetes. Configure persistent storage and verify data persistence after Pod deletion.

## 2. Technologies Used
- Kubernetes
- Minikube
- Docker
- MySQL 8.0
- phpMyAdmin
- Persistent Volume (PV)
- Persistent Volume Claim (PVC)

## 3. Persistent Volume

Created mysql-pv.yaml.

Configuration:
- Storage: 2Gi
- Access Mode: ReadWriteOnce
- Reclaim Policy: Retain
- Storage Class: manual
- Storage Type: hostPath

## 4. Persistent Volume Claim

Created mysql-pvc.yaml.

The PVC requests 2Gi storage and binds to mysql-pv.

Verified using:

kubectl get pv,pvc

Both resources reached Bound status.

## 5. MySQL StatefulSet

Created mysql-statefulset.yaml.

Configuration:
- Image: mysql:8.0
- Replicas: 1
- Database: task4db
- Container Port: 3306
- Persistent Mount: /var/lib/mysql

A Kubernetes Secret stores the MySQL credentials.

## 6. phpMyAdmin Deployment

Created phpmyadmin.yaml.

Configuration:
- Image: phpmyadmin:latest
- Replicas: 1
- MySQL Host: mysql
- MySQL Port: 3306
- Service Type: NodePort
- NodePort: 30080

phpMyAdmin was used to access and manage the MySQL database.

## 7. Sample Database and Records

Created database:
task4db

Created table:
students

Inserted three sample student records and verified them using:

SELECT * FROM students;

## 8. Data Persistence Test

Deleted the MySQL Pod:

kubectl delete pod mysql-0

Waited for the StatefulSet to recreate the Pod.

Checked the database again:

USE task4db;
SELECT * FROM students;

The previously inserted records were available after Pod recreation.

This demonstrates persistent data storage through PV and PVC.

## 9. PV and PVC Architecture

Persistent Volume (PV):
Provides the actual storage resource.

Persistent Volume Claim (PVC):
Requests storage from the available PV.

MySQL StatefulSet:
Mounts the PVC at /var/lib/mysql.

phpMyAdmin:
Connects to MySQL through the Kubernetes mysql Service.

## 10. Troubleshooting

### Issue 1: MySQL ImagePullBackOff
MySQL image download failed because the Docker Hub connection was reset.

Solution:
Downloaded the image locally and loaded it into Minikube:

docker pull mysql:8.0
minikube image load mysql:8.0

### Issue 2: YAML Indentation Error
The MySQL StatefulSet YAML contained incorrect indentation.

Solution:
Corrected the YAML structure and applied it again.

## 11. Conclusion

Successfully deployed MySQL using StatefulSet, configured PV and PVC, deployed phpMyAdmin, inserted sample records and verified data persistence after Pod deletion.
