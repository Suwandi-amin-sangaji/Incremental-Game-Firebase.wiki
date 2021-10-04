# <a name="template"></a>Technical Design Document
Incremental Game Firebase

---
## <a name="contentVersionHistory"></a>Content version history 
<table>
    <thead> 
        <th>Time</th> 
        <th>Ver</th>
        <th>Author</th>
        <th>Changes</th>
    </thead>
    <tbody>
        <tr>
            <td>04-10-2021</td>
            <td>0.0</td>
            <td>Suwandi A</td>
            <td>Initial document</td>
        </tr>
        <tr>
            <td>05-10-2021</td>
            <td>0.1</td>
            <td>Suwandi A</td>
            <td>Add class diagram and activity diagram.</td>
        </tr>
        <tr>
            <td>05-10-2021</td>
            <td>0.1.1</td>
            <td>Suwandi A</td>
            <td>Fix some formats</td>
        </tr>
        <tr>
            <td>05-10-2021</td>
            <td>0.1.2</td>
            <td>Suwandi A</td>
            <td>Change activity diagram</td>
        </tr>
    </tbody>
</table>

---
## <a name="toc"></a>Table of Content
[Template Version history](#template)  
[Content version history](#contentVersionHistory)  
[Table of Content](#toc)  
1. [Introduction](#introduction)
2. [Technical Overview](#technicalOverview)  
    2.1. [Target System Requirements](#targetSystem)  
    2.2. [Tools Used](#toolsUsed)  
    2.3. [Engines & Middleware](#enginesAndMiddleware)  
    2.4. [File Format](#fileFormat)  
    2.5. [Technical Code](#technicalCode)  
3. [Technical Feature](#technicalFeature)  
    3.1. [Unlock Resource](#unlockResource)  
    3.2. [Upgrade Level Resource](#upgradeResource)  
    3.3. [Auto-Collect Gold](#autoCollect)  
    3.4. [Tap to Collect Gold](#tapGold)  
    3.5. [Achievement](#achievement)  
    3.6. [Local Save Game](#localSaveGame)  
    3.7. [Cloud Save Game](#cloudSaveGame)  
4. [Technical Design](#technicalDesign)  
    4.1. [Class Diagram](#classDiagram)  
    4.2. [Activity Diagram](#activityDiagram)  
5. [Administrative Data](#administrativeData)  
    5.1. [Firebase](#firebase)  
6. [Other Notes](#notes)

---
## <a name="introduction"></a>1. Introduction
Game Incremental, yaitu sebuah game casual dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.
Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).


### <a name="purpose"></a>1.1. Purpose & Objective
Incremental Game ditargetkan untuk pemain _casual_ yang tidak ingin bermain terlalu sering melainkan hanya untuk menghabiskan waktu. Kategori permainan ini adalah _Game Idle_ dimana pemain tidak perlu melakukan apapun untuk bermain.
Permainan ini bertujuan untuk meng-_upgrade_ setiap _resource_ yang ada untuk meningkatkan _level_-nya dan mendapatkan _gold_ lebih banyak dari _resource_ tersebut dengan jumlah yang sesuai _level_ dari _resource_-nya.

### <a name="scope"></a>1.2. Project Scope
Pada permainan ini akan diimplementasikan fitur-fitur berikut:  
- _Unlock resource_
- _Upgrade level resource_
- _Auto-collect gold_
- _Tap to collect gold_
- _Achievement_
- _Local save game_
- _Cloud save game_

---
## <a name="technicalOverview"></a>2. Technical Overview
### <a name="targetSystem"></a>2.1. Target System Requirements
<strong>Platform/OS: </strong>Android 4.2.2 API Level 31 <br>
<strong>RAM: </strong>512MB

### <a name="toolsUsed"></a>2.2. Tools Used
<table>
    <thead> 
        <th>Users</th> 
        <th>Tool</th>
        <th>Use</th>
    </thead>
    <tbody>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Java SDK</td>
            <td>jdk_v1.8.0_152. and android-ndk-r16b</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Android SDK</td>
            <td>Android API 31 Level 31</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Unity</td>
            <td>2018.4.36f1</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Firebase SDK</td>
            <td>Firebase Unity SDK</td>
        </tr>
    </tbody>
</table>

### <a name="enginesAndMiddleware"></a>2.3. Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. UI dalam game pun akan menggunakan fitur Canvas UI dari Unity untuk mempermudah pengerjaan. 
Untuk fitur _save cloud_ akan menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.

### <a name="fileFormat"></a>2.4. File Format
<table>
    <tbody>
        <tr>
            <td><strong>Assets</strong></td>
            <td>.png</td>
            <td>Images used in game</td>
        </tr>
        <tr>
            <td><strong>Code script</strong></td>
            <td>.cs</td>
            <td>Game script</td>
        </tr>
    </tbody>
</table>

### <a name="technicalCode"></a>2.5. Technical Code
#### 2.5.1. Technical Specification
<table>
    <tbody>
        <tr>
            <td><strong>Platform:</strong></td>
            <td>Android Mobile</td>
        </tr>
        <tr>
            <td><strong>Programming language:</strong></td>
            <td>C#</td>
        </tr>
    </tbody>
</table>

---
## <a name="technicalFeature"></a>3. Technical Feature
### <a name="unlockResource"></a>3.1. Unlock Resource
_Resource_ dalam game ini ada 4 macam yaitu:
- Click
- Pegawai Magang
- Pegawai Tetap
- Manager

Semua _resource_ dapat di-_unlock_ kecuali _resource_ pertama, yaitu "Click". _Resource_ dapat di-_unlock_ sesuai dengan harga _unlock_-nya.

#### 3.1.1. Implementation 1 - Active/Deactive Game Object
Setiap <strong>_resource unlock cost_</strong> merupakan _game object_ sehingga ketika _game object_ tersebut _active_ maka _resource_ yang mewakili _game object_ <strong>_resource unlock cost_</strong> tersebut akan ter-_unlock_.

#### 3.1.2 Selected Implementation
Fitur _unlock resource_ akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya.

### <a name="upgradeResource"></a>3.2. Upgrade Level Resource
Setiap _resource_ dapat diupgrade _level_-nya sehingga _gold_ yang didapatkan dari _resource_ itu lebih banyak

#### 3.2.1. Implementation 1 - Private Property
Tingkat _level_ disimpan di dalam _property_ pada kelas masing-masing _resource_ dengan _access private_. Setiap _button_ "Upgrade" diklik maka _level_ dinaikkan satu.

#### 3.2.2. Selected Implementation
Menggunakan _private property_ sehingga _level_ tidak dapat diubah oleh kelas lain.

### <a name="autoCollect"></a>3.3. Auto-Collect Gold
_Player_ akan mendapatkan _gold_ secara otomatis tanpa perlu _tap_ koin setiap detik. Jumlah _gold_ yang didapatkan per detik adalah 10% dari _output gold_ normal (dengan _tap_ koin)

#### 3.3.1. Implementation 1 - Game Manager
_Game manager_ akan mengeksekusi fungsi _auto-collect_ setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah _gold_ yang didapat lalu tambahkan ke _property_ total _gold_ pada _game manager_.

#### 3.3.2. Selected Implementation
Karena _property_ total _gold_ memiliki _access private_ maka eksekusi _auto-collect_ harus dilakukan di dalam Game Manager.

### <a name="tapGold"></a>3.4. Tap to Collect Gold
_Player_ dapat men-_tap_ ikon koin pada layar untuk mendapatkan _gold_ lebih banyak. Banyaknya _gold_ yang didapat setiap _tap_ adalah total _output gold_ setiap _resource_ yang sudah ter-_unlock_. _Output_ setiap _resource_ dihitung dengan rumus  
`BaseOutput * level`.

#### 3.4.1 Implementation 1 - Tap Area
Membuat _game object_ Tap Area yang mencakup semua area yang dapat di _tap_ oleh _player_ untuk mendapatkan _gold_. Kemudian tambahkan _event listener_ `OnPointerDown`

#### 3.4.2. Selected Implementation
Dengan menggunakan `Tap Area` maka _player_ tidak harus _tap_ koin dengan sangat akurat, dengan begitu player dapat _tap_ dimana saja asal didalam `Tap Area` tersebut.

### <a name="achievement"></a>3.5. Achievement
_Player_ akan mendapatkan _achievement_ setiap kali _unlock resource_ baru.

#### 3.5.1. Implementation 1 - Achievement Singleton Class
Buat singleton untuk meng-_handle_ ketika _player unlock resource_ baru.

#### 3.5.2. Selected Implementation 
Untuk meng-_handle_ _achievement_ hanya diperlukan satu _instance_ saja, oleh karena itu gunakan singleton.

### <a name="localSaveGame"></a>3.6. Local Save Game
Semua _progress player_ akan disimpan di sebuah _file save game_, sehingga ketika _game_ keluar _progress_ tidak di-_reset_.

#### 3.6.1. Implementation 1 - PlayerPrefs
`PlayerPrefs` dapat digunakan untuk menyimpan _save game_.

#### 3.6.2. Implementation 2 - File
Buat _file save game_ secara manual sehingga dapat dienkripsi dengan metode apapun.

#### 3.6.3. Selected Implementation
_Save game_ akan menggunakan `PlayerPrefs`, karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### <a name="cloudSaveGame"></a>3.7. Cloud Save Game
_Save game_ lokal akan dikirim ke _server cloud_.

#### 3.7.1. Implementation 1 - Firebase
_File save game_ akan dikirim ke Storage Firebase. Implementasi ini memerlukan `Firebase Unity SDK`.

#### 3.7.2. Implementation 2 - Amazon S3 Bucket
_File save game_ akan disimpan di cloud storage Amazon S3 Bucket

#### 3.7.3. Selected Implementation
_File save game_ akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi _mobile_.

---
## <a name="technicalDesign"></a>4. Technical Design
### <a name="classDiagram"></a>4.1. Class Diagram
![Class Diagram](https://lh3.googleusercontent.com/RU1u4NX1N8WaEgosHy0uTitDmhJByNG9ombOxt-Za_GJfHXU8qR7snmLzOtr_yiYC545J8mO3NqTfo8GDqqjqLpDPsIDzbZHvMQtaMQzQJS-GAReVF11pS39wWDBikstF72eFrbWqskpWJmxRH1LQPccDKaagpaufGvE0Z4jHr_KqA-PRQAPa_aqo1Wb1zbSTTg07idxACMU_Loq9ceF58Y7pHE5TWIXv54wA4Hkketw8mxmcHoNI_MFXxOad75vq8O79TS9Dz_Io60m25IzseWMXv5zkD0KXZAP7asJAHaB1XzrHWNrdBXxEh0psJzm49m7ApNwOgajEpFRNKlSEoPYvCFQXDWFlaK6-ociIVW-lylK3cOWDkjZ1W0oXSgNCTZ39iMjquzvTkZGUvZpQryw4KOy-zmI2oJvHJclwfMfh2N6Gir1nYponrZElo_-e89ncxXwMR8_DmdISEsg_L8W8ucfL_Giv44mtpHdXUm3pl-VAJ7K_c70OV5flSEFk1_i0PqfgJmc-Kpn-sO-0BLyQS4NdATV3LiaRnNi3Dyml1LaoHw4zD-9niDaGcAFX35B59Q-ya63wEpMDSKXE8Q-T-_jNh7ckLskAxonZD1ykS-ifldW3q3JZ7f4oTaeGQdNFzkoIvmB1_F9l9gqEmX5_10VzF8UjIT02Azzxt_YsYJUYX1d-P7n6hUlVNtdPf4i7kGZJgvH8Jq9nWvKrATC=w751-h612-no?authuser=0)
### <a name="activityDiagram"></a>4.2. Activity Diagram
![Activity Diagram](https://lh3.googleusercontent.com/Y_zhCYd4VX3X-WuTna9e3cum0bUciY-JJ_09Nqo_ioLpFjyqnzms1McvNi0wrEzEfCKS8eGwf-MSyd9X9IKBEpwOS_123gcjK7QtWz7eK4qrk5BHGF-5vdiW2TVQpzoslBNMauacdvWAMrofEwQf8ov8bYou2CJPX8B746U3xrghM-DIvVdG7zXkB81iip-IaTZyZiuHcW4JVcDb-zkMjAVbX0xO0pz4CpkcVgpxvhFRc5hh8svhMGU6bjds4_UITrZV2yZx-mf11bORkCIDKfmvq0sU9-z2KBwGTu4CAgP7rs4Uy1CaL7CgS5jXp-3wrVd1RGn5eVKqn9q6F8oQ7poOh6dQam7UMt55_mT5o2JyzLrbkvB5m4OC8o1JZ1NEr_0NDC2J38_fR2ZDHee5PBtbUWn4A30oghtEHMCWeRI-uwcHT37LWYlFzodpS7pVpnqCkD2xhlvn-q1yxU_JAKgdmRz6MBGmEYVvpHKo1eCS6MCHnKUOZD6x7iM8EeoJbV8CepeMfMo8W0MhxS7Gruza-ZnU2XaJm1oZZ6pLXu05CpuPdq9JxbKTXINK5wub-MoSt8-f2qPISsRRS_9Gm4H0N_95yGg4QDBcxXuN3qx2LIFIhyPodEYUAsasoPR_8utyLtjz3FoWvQp0W_xvoGD5cncLWRwIhmMcfEkSFk12__lrYJsegBg38h8jfCuJqAZOWgbwi_BHjmUU7-OrHL-e=w1277-h511-no?authuser=0)

---
## <a name="administrativeData"></a>5. Administrative Data
### <a name="firebase"></a>5.1. Firebase
<table>
    <tbody>
        <tr>
            <td><strong>Email</strong></td>
            <td>Send message to <a href="https://github.com/Suwandi-amin-sangaji">Suwandi Amin Sangaji</a> for information.</td>
        </tr>
    </tbody>
</table>

---
## <a name="notes"></a>6. Other Notes
Dokument Technical Design Document Untuk Menyelesaikan Tugas Dari Dilo Academy
<p class="footer-text">Copyright &copy; by <a href="http://suwandiaminsangaji.xyz" target="_blank">Suwandi Amin Sangaji</a></p>