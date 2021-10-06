# Content version history

|Time	|Ver	|Author	|Changes/improvement|
| ------ | ------ | ------ | ------ |
|10-09-2021	|0.0	|Filzi	| |
|06-10-2021	|0.1	|Filzi	|Penerapan Firebase|


# 1	Introduction

Incremental Game merupakan sebuah idle game di mana player diharuskan untuk meng-tap layar game untuk meningkatkat poindan membuka beberapa fitur. Game ini akan mengimplementasikan fitur Unlock dan Upgrade Resource dan juga mengimplementasikan fitur Achievement.
## 1.1	Purpose & Objective

Incremental game iniditargetkan untuk pemain casual, terutama penggemar game idle agar dapat dimainkan di sela-sela aktifitas pemain.
Target utama game ini adalah untuk mendapatkan poin sebanyak mungkin. Pemain dapat meningkatkan resource yang didapatkan dengan meng-unlock atau meng-upgrade resource yang ada.


## 1.2	Project Scope

Pada game ini dimplementasikan fitur-fitur berikut:
* Unlock and Upgrade Resource
* Achievement
* Save/Load data game

# 2	Technical Overview
## 2.1	Target System Requirements
Platform/OS: Android 4.1 API level 16

RAM: 512MB
## 2.2	Tools Used
|Users	|Tool	|Use|
| ------ | ------ | ------ |
|Prog	|Java SDK	|Jdk_v1.8.0 and jre_v1.8.0|
|Prog	|Unity	|Ver 2018.3.6f1|
## 2.3	Engines & Middleware
Game akan ini dibuat dengan Unity2D game engine. Untuk UI game ini kita menggunakan Canvas UI dari Unity untuk mempermudah pengerjaan

## 2.4	File Format
|File type	|Extension	|Description|
| ------ | ------ | ------ |
|Assets	|.png	|Image used in game|
|Code script	|.sc	|Game script|

## 2.5	Technical Code
### 2.5.1	Technical specification
|Type	|Description|
| ------ | ------ |
|Platform:	|Android Mobile|
|Programming Language:	|C#|

 

# 3	Technical Feature
## 3.1	Penambahan Resouce
Pada game resouce akan bertambah sesuai bagaimana pemain memainkannya.

### 3.1.1	Solution 1  - Collect by Tap
Membuat script dimana resouce akan bertambah apabila pemain malakukan tap pada game UI.
### 3.1.2	Solution 2 – Auto Collect
Membuat script dimana resource akan bertambah seiring waktu permainan berjalan.
### 3.1.3	Selected Implementation
Menerapkan collect by tap dan auto collect dalam penambahan resource


### 3.2	Save/Load Data
Pada game ini, kita dapat menyimpan data game yang sudah dimainkan dan dapat di load suatu saat.

### 3.2.1	Solution 1  - Local Storage
Menggunakan local storage untuk meyimpan data permainan.
### 3.2.2	Solution 2 – Firebase
Menggunakan firebase untuk meyimpan data permainan dan mengharuskan pemain mengaktifkan jaringan internet.
### 3.2.3	Selected Implementation
Menerakan metode penyimpanan local storage dan firebase dan membiarkan pemain memilih penyimpanan yang akan diload.




# 4	Technical Design
## 4.1	Class Diagram

![Class Diagram](https://github.com/darkcaster24-byte/Incremental-Game/blob/3a2fd558278a10bc0009de5ba5375610a8a708f2/IncrementalGame(ClassDiagram).drawio.png)

4.2	Activity Diagram

![Activity Diagram](https://github.com/darkcaster24-byte/Incremental-Game/blob/3a2fd558278a10bc0009de5ba5375610a8a708f2/IncrementalGame(Activity%20Diagram).drawio.png)

 


# 5	Administrative Data
## 5.1	Server
|Item	|Value	|Note|
| ------ | ------ | ------ |
|Host IP|		
|Domain name|		
|Username|		
|Password|
		
## 5.2	Database
|Item	|Value	|Note|
| ------ | ------ | ------ |
|Host IP|		
|Domain name|		
|Server username|		
|Sserver password|		
|DB username|		
|DB password|		
## 5.3	Other
|Item	|Value	|Note|
| ------ | ------ | ------ |
|Google store account|		
|Apple developer id|		
|Username|		
|Password|		

6	Reusable Codes


7	Other Notes
 

