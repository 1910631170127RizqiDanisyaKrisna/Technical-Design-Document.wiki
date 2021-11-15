[Incremental Game]
# Content version history
| Time	     |  Ver  |	Author               |	Changes/improvement               |
|------------|-------|-----------------------|------------------------------------|
| 09-09-2021 |	0.0  |	Rizqi Danisya Krisna |	Initial Document                  |
| 09-09-2021 |	0.1  |	Rizqi Danisya Krisna |	Introduction & Technical Content  |
| 30-09-2021 |	0.2  |	Rizqi Danisya Krisna |	Pembuatan Game Save Lokal         |
| 30-09-2021 |	0.3  |	Rizqi Danisya Krisna |	Penambahan Fungsi Save Firebase   |  
________________________________________
# Table of Content
*Template Version history1
* Content version history2
* Table of Content3
* 1Introduction4
* 2Technical Overview4
*	2.1Target System Requirements4
*	2.2Tools Used4
*	2.3Engines & Middleware5
*	2.4File Format5
*	2.5Technical Code5
*	3Technical Feature5
*	3.1Feature A5
*	3.2Feature B6
*	4Technical Design6
*	4.1System Architecture6
*	4.2Class Diagram7
*	4.3Database Diagram8  

# 1 Introduction
***
Incremental Game merupakan game yang dikenal sebagai game game mengklik, atau game ketuk adalah game video yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. Game ini adalah game casual yang sangat simple dan mudah dipahami pemain dan dari teknikalnya Game ini akan memiliki sistem upgrade item untuk meningkatkan kemampuan dalam game, Game ini mampu menyimpan data permainan secara offline dan online dengan menggunakan Firebase.
## 1.1 Purpose & Objective
***
Incremental Game ditargetkan untuk pemain casual, terutama penggemar game passive clicker agar dapat dimainkan disela-sela aktifitas para pemain. Target utama dalam game ini mendapatkan score dan koin sebanyak mungkin dibantu dengan fitur upgrade yang akan menambah keseruan tersendiri dari game tersebut. Pemain dapat memilih fitur mana yang mau ditingkatkan dengan memiliki cukup koin.
## 1.2 Project Scope
***
Fitur yang diimplementasi pada game ini
*	Tap / Click
*	Auto-collect system
*	Upgrade level
*	Audio
*	Unlock resources
*	Achievement
*	Load from local
*	Load from cloud firebase
________________________________________
# 2 Technical Overview
***
## 2.1 Target System Requirements
***
Platform/OS: Android 4.1 API level 16 RAM: 512MB
## 2.2 Tools Used
***
|Users |             Tool              |	    Use           |
|------|-------------------------------|--------------------------|
|Prog  |	Java SDK               |jdk_v1.8.0 and jre_v1.8.0 |
|Prog  |	Unity	               |Ver 2018.3.6f1            |
|Prog  |	Firebase SDK for Unity |	8.3               |
***
## 2.3 Engines & Middleware
***
Game ini akan dibuat dengan menggunakan Unity2D game engine Versi 2018.3.3f.
## 2.4 File Format
File	type Extension	Description
Asset	.Png	Image Asset
Script	.Cs	Game Script
Audio	.Wav	Game Audio Asset
# 2.5 Technical Code
## 2.5.1 Technical specification
***
Type	Description
Platform	Android
Programming	Language C#
________________________________________
# 3 Technical Feature
## 3.1 Fitur A
***
koin akan selalu dihasilkan dengan cara tap playfield game namun itu akan membuang waktu yang cukup lama untuk mengumpulkan koin sebanyak mungkin.
## 3.1.1 Solution 1
***
Pada game diberikan fitur autocollect system, dengan fitur itu meski pemain tidak tap area bermain tetap bisa mendapatkan pemasukan koin meski dengan jumlah yang ditentukan oleh system autocollect.
## 3.1.2 Solution 2
Pada game diberikan fitur upgrade item, dengan ini pemain mampu meningkatkan system autocollect bahkan bisa mendapatkan pendapatan koin dalam sekali klik dengan jumlah banyak berdasarkan level peningkatan item yang sudah dibeli dan upgrade sebelumnya.
## 3.1.3 Selected Implementation
Solusi kedua tampak lebih menyenangkan dan juga seru terdahadap pemain yang mana bisa meningkatkan kemampuan tap dalam mengumpulkan koin dengan berinteraksi langsung kepada game.
## 3.2 Achievement
Player akan mendapatkan achievement saat kondisi yang dibutuhkan terpenuhi.
## 3.2.1 Solution 1
Menggunakan singleton berupa "AchievementManager" yang mengatur dan mencek kondisi untuk achievement, dan juga bertugas untuk memberi informasi (dapat berupa UI dan Audio) bahwa player telah men-unlock achievement.
## 3.2.2 Solution 2
Menggunakan event, ini adalah salah satu implementasi dari observer pattern namun built-in pada bahasa C# dan Unity. Event tersebut akan di-invoke saat kondisi yang dibutuhkan terpenuhi dan membuat semua listener merespon event tersebut. Listener dapat berupa "UIController" maupun "AudioController" untuk memberikan informasi bahwa player telah men-unlock sebuah achievement.
## 3.2.3 Selected Implementation
Implementasi yang dipilih adalah menggunakan singleton, karena scope project sudah tidak membutuhkan event yang memiliki banyak listener, menggunakan singleton dapat memudahkan proses development karena tidak harus membuat semua listener.
## 3.3 Save System (Local)
Player akan bisa menyimpan progress gamenya secara offline (local).
## 3.3.1 Solution 1
Menggunakan Unity PlayerPrefs, PlayerPrefs memungkinkan untuk menyimpan data berupa Key-Value pair, dan lokasi untuk penyimpanannya sudah didefinisikan oleh Unity.
## 3.3.2 Solution 2
Menggunakan File, dengan cara ini data yang disimpan dapat berupa object yang kompleks juga file format dapat disesuaikan dengan kebutuhan.
## 3.3.3 Selected Implementation
Implementasi yang dipilih adalah menggunakan PlayerPrefs, cara ini mudah untuk digunakan, dan cocok pada scope game ini yang tidak membutuhkan data yang terlalu kompleks.
# 3.4 Save System (Cloud)
Player akan bisa menyimpan progresnya secara online (cloud) dan juga dapat dilihat melalui firebase untuk perkembangan permainannya.
## 3.4.1 Solution 1
Menggunakan server dan database yang dibuat sendiri. Membutuhkan waktu untuk membuat servernya, namun spesifikasi server dapat disesuaikan dengan kebutuhan.
## 3.4.2 Solution 2
Menggunakan cloud service provider, seperti firebase. Membutuhkan SDK yang didapat dari providernya, juga harus mengikuti dengan EULA yang dimiliki provider, dan juga berbayar walaupun memiliki fitur gratis yang terbatas.
## 3.4.3 Selected Implementation
Implementasi yang dipilih adalah menggunakan firebase. Karena scope gamenya hanya membutuhkan untuk menyimpan data sederhana, dan menggunakan fitur gratis yang disediakan firebase sudah cukup.
________________________________________
# 4 Technical Design
## 4.1 Class Diagram
![](https://drive.google.com/uc?export=view&id=1QQHCkIISSXrSx1j-dGuhq8vCnWFeavlV)
 
## 4.2 Activity Diagram
![](https://drive.google.com/uc?export=view&id=1p_WiUfMClWPtYegGyjxJSdg-_grgF4Xs)
 
________________________________________
# 5 Adminitrative data
Firebase Account : danisyakrisna7@gmail.com

