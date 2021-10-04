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
            <td>19-06-2021</td>
            <td>0.0</td>
            <td>cloudenum</td>
            <td>Initial document</td>
        </tr>
        <tr>
            <td>21-06-2021</td>
            <td>0.1</td>
            <td>cloudenum</td>
            <td>Add class diagram and activity diagram.</td>
        </tr>
        <tr>
            <td>21-06-2021</td>
            <td>0.1.1</td>
            <td>cloudenum</td>
            <td>Fix some formats</td>
        </tr>
        <tr>
            <td>21-06-2021</td>
            <td>0.1.2</td>
            <td>cloudenum</td>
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
