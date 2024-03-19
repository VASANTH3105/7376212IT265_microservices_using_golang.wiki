## Welcome to the 7376212IT265_microservices_using_golang wiki!

## 1 => Created a repo with the repo-name "7376212IT265_microservices_using_golang"
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/29148810-91a1-4954-92fb-5052fdb13eb2)


## 2 => Installed VsCode for windows-64bit
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/53d6e84e-5ec1-4b4e-82e8-05dc03979a36)


## 3 => Download Golang std version and set up in your local system.
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/dd1483b6-eccd-43da-87dc-8a688a3ae337)


## 4 => Download Postman 
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/e7121a85-5bb7-4467-86e4-7c775a70e3e4)

## 5 => Docker Hub account creation
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/8d065686-3b9a-4b6c-8e09-59348b405292)

## 6 => Testing helloWorld message in server with port 8080
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/63800039-fbeb-43e8-bf07-93e492fe9088)

![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/af4edbfc-8e5d-45d4-a8c8-4cd9cc2016e2)

## 7 => Docker image build.
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/fb03d899-1af6-45bb-bde1-f3b6d33f8137)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/81153e2b-9cdf-41fa-b1c2-805d8248b861)

## 8 => Docker image multistage
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/25fc086a-8845-478a-983b-5799a4b63f85)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/c641f75b-9173-43c3-a618-78435ea88534)

## 9 => Docker Login
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/c1dac395-e9b6-465b-8db7-21caadcabbde)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/106f9299-d8fa-4580-ac6b-271014486566)

## 10 => Pushing images in DockerHub (repo)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/a5115856-fc6a-47f6-94df-bcbf00138ae2)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/529af448-22e9-418e-8892-ca9d57e72d3d)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/91a4d5e6-ce40-4d99-b2d1-db238d5192b5)

## 11 => Git pull & merge
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/10b97c6d-e00a-40ab-80ac-fcd6a933de97)

## 12 => Git remote repo 
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/19181bf4-9193-416d-828f-227d07447287)

## 13 => Successfully pushed in Git remote repo
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/3760c65e-12d8-477e-8284-693ca5a9f7bb)

## 14 => Created program to print Name using for Loops/Iterations/Flow Control
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/75e72c62-ce21-4043-918b-879f6f920d26)

## 15 => To create a module & Call your code from another module
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/242094f4-959c-41df-9435-6a2d2de254df)
### Code:
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/5ce8be1b-cc8a-4beb-9013-4e31f7c09a30)

### Output:
##    Hi, VASANTH. Welcome to GoLang one credit course!

## 16 => Program for accessing the external module [Important concept]
### 16.0 => Create an external repo, code some math functions and create an go.mod file and push it in remote repository
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/33d9d181-91bc-42a9-8107-87c12adf2d1f)

### 16.1 => Create a directory in your local system
>>go mod init hello
### 16.2 => Write a main function to call remote module function first specify your remote module repo path in your import area.
To fetch the external library run this command
>>go mod tidy
### 16.2 => Your go.mod is updated:
>>require github.com/softchris/math v0.2.0
### 16.3 => External library functions are imported in your local system
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/4ef91612-4e3b-4772-b153-1362ced5d276)
### 16.4 => This is Go’s way of keeping track of how to build the app by referencing to the go module 
### 16.5 => Run you file
>>go run <file_name>.go (In my case exeExternal.go)
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/0dd96a10-70cf-47a1-89e8-0eea3858f07d)

## 17 => Finally update your GitHub Repository.
>>git pull origin main
>>git push -u origin main
## 18 => Review your Repo 
##Check out my LinkedIn post
https://www.linkedin.com/posts/vasanth-s-88a73324a_building-micreservices-using-golang-activity-7175679887058329601-sRG6?utm_source=share&utm_medium=member_desktop

##Thanks you Visiting do Follow
![image](https://github.com/VASANTH3105/7376212IT265_microservices_using_golang/assets/122204153/7e5bcef1-4d17-494a-b9e0-feb0baf9ca30)





