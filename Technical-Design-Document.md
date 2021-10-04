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
            <td>04-10-2021</td>
            <td>0.1</td>
            <td>Suwandi A</td>
            <td>Add class diagram and activity diagram.</td>
        </tr>
        <tr>
            <td>04-10-2021</td>
            <td>0.1.1</td>
            <td>Suwandi A</td>
            <td>Fix some formats</td>
        </tr>
        <tr>
            <td>04-10-2021</td>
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