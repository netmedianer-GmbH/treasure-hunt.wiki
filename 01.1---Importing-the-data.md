Importing the data
# **Dokumentation Treasure Hunt**
## **Über Treasure Hunt**
Hier erfolgt eine Kurzbeschreibung inkl. Use Case und Hintergrundinfos, Übersicht

## **Deployment Guide**
### **Voraussetzungen**
Um zu starten benötigst du: 
* SharePoint
* Teams
* Power Apps
* App Package (Power App & Table Imports)

---

### **Erste Schritte "Treasure Hunt Systems"**

Damit die App Treasure Hunt später in jeden beliebigen Teams-Kanal eingebunden werden kann, schaffen wir in diesem Schritt die Voraussetzungen dazu. 
1. Erstelle ein neues Teams, am besten mit Namen wie "Treasure Hunt Systems" oder "Treasure Hunt Install".
![Team Creation](./Screenshots/1_Create_a_Team.png)

2. Öffne nun über das Menu (3 Punkte) Teams in SharePoint
![Team Creation](./Screenshots/3_Open_in_SharePoint.png)

 ***Achtung: Um fortfahren zu können, ist der Download des App Packages notwendig.***

Als nächstes müssen die passenden Daten-Listen hochgeladen werden. Gehe dazu auf "Home" und wähle "Neue Liste hinzufügen". 
![Add Lists](./Screenshots/4_Add_new_list.png)
Wähle die Option "Von Excel importieren".
![Add Lists](./Screenshots/5_List_from_Excel.png)

 
Wähle nun die erste Liste (TH_Configuration) aus und wiederhole die nächsten Schritte, bis alle vier Listen hochgeladen sind. 
![Add Lists](./Screenshots/6_Upload_file.png) 
![Add Lists](./Screenshots/7_Import_Lists.png)

***Aber Achtung: Folgende Einstellungen müssen beim Upload der Listen angepasst werden!***

* Entferne bei allen Listen die Ziffern- und Buchstabenreihenfolge im Namen
![Add Lists](./Screenshots/8_Delete_Name.png)
![Add Lists](./Screenshots/9_Change_Name.png)

* Klicke nun auf Home und lade die nächste Liste hoch.
![Add Lists](./Screenshots/10_Back_to_home.png)


* ***Achtung: Bei Liste TH_I18N und TH_Questions muss im Feld Locale die Einstellung Choice ausgewählt werden!***
![Add Lists](./Screenshots/11_ListI18N_Local.png)
![Add Lists](./Screenshots/12_ListI18N_Local_Choice.png)

**Hast du daran gedacht, diesen Schritt auch für die Liste TH_Questions durchzuführen? Dann kann es weitergehen.**


---

### **Zweite Stufe - Power Apps einrichten**

In der zweiten Phase muss nun die PowerApp installiert und die Einstellungen angepasst werden.

Klicke im Menü oben links auf "Alle Apps" und wähle "Power Apps" aus.

![Install PowerApps](./Screenshots/13_Open_Menu.png)
![Install PowerApps](./Screenshots/14_Open_PowerApps.png)

Gehe im linken Menü zu Apps und klicke nun "Canvas-App importieren". Anschließend wähle den Zipordner "powerapp" aus, den du dir im App-Package zu Beginn heruntergeladen hast. 


![Install PowerApps](./Screenshots/15_Got_to_Apps.png)
![Install PowerApps](./Screenshots/16_Import_Canvas_App.png)

***Achtung: Es ist entscheidend, dass sich die Dateien nach wie vor in einem ZIP-Ordner befinden und nicht extrahiert wurden!***
![Install PowerApps](./Screenshots/17_Upload_Package.png)
![Install PowerApps](./Screenshots/18_Add_Zip_folder.png)


***Achtung: Bevor der Import starten kann, muss folgende Einstellung verändert werden:***
* Klicke im Feld "Import Setup" auf "Update" und wähle nun stattdesen "Create as new" aus.
*  Klicke nun auf "Importieren". 

![Install PowerApps](./Screenshots/19_Change_Setting.png)
![Install PowerApps](./Screenshots/20_Change_Update_to_New.png)
![Install PowerApps](./Screenshots/21_Import.png)

Der grüne Haken zeigt an, dass der Import nun funktioniert hat.
![Install PowerApps](./Screenshots/22_Import_completed.png)

Gehe jetzt im linken Menü auf "Apps" und öffne über die 3 Punkte den Bearbeitungsmodus:
![Edit PowerApps](./Screenshots/23_Go-to-Apps.png)
![Edit PowerApps](./Screenshots/24_Edit_Power_App.png)

Beastätige, dass die APp auf SharePoint und Teams zugreifen darf. 

![Edit PowerApps](./Screenshots/25_Allow-permissions.png) 


Um die nächsten Schritte auszuführen, klicke auf folgendes Symbol: 
![Edit PowerApps](./Screenshots/26_Settings.png) 

Die aufgeführten SharePoint Listen müssen nun mittels Rechtklick jeweils entfernt werden.

 ![Edit PowerApps](./Screenshots/27_Delete_Lists.png)
 ![Edit PowerApps](./Screenshots/28_Remove-SharePoint-Lists.png)

Im nächsten Schritt werden die richtigen Listen hinzugefügt.
* Klicke dazu im linken Menü auf "Add Data"
* Wähle unter Conncetors "SharePoint" aus

![Edit PowerApps](./Screenshots/29_Add-new-lists.png)

Anschließend suche im Feld "Connect to a SharePoint site" den passenden SharePoint "Treasure Hunt Install". 

***Wird die passende SharePoint Seite nicht unter Recent Sites angezeigt, füge im oberen Feld die passende URL ein.***

![Edit PowerApps](./Screenshots/30_Connect-SharePoint.png)

Nachdem der entsprechende Treasure Hunt SharePoint ausgewählt wurde, werden die vier Listen angezeigt. Wähle die vier Listen aus:

![Edit PowerApps](./Screenshots/31_Choose-lists.png)

Verbinde nun den SharePoint mit der Power App.

Gehe jetzt zum Menüpunkt "File" und klicke auf  "Speichern".

![Edit PowerApps](./Screenshots/32_Go-to-file.png)
![Edit PowerApps](./Screenshots/33_Save.png)

Nun kannst du die App veröffentlichen. Dazu musst du bestätigen, dass du die bearbeitete Version veröffentlichen möchtest:

![Edit PowerApps](./Screenshots/34_publish.png) ![Edit PowerApps](./Screenshots/35_Commit-Publish.png)

Nachdem die App nun veröffentlicht ist, muss sie noch freigegeben werden, damit sie auch spielbar wird. Klicke dazu auf Freigeben: 

![Edit PowerApps](./Screenshots/36_Share.png)

Im nächsten Schritt müssen die Einstellungen angepasst werden. Gebe im Feld "jeder" ein und wähle dann die Option "All Users". Als nächstes sollte der Haken im Feld "Send an email invitation to new users" **entfernt** werden, da sonst **alle** Personen deiner Organisation benachrichtigt werden. 

![Edit PowerApps](./Screenshots/37_Share_Settings.png)

---

### **Dritte Stufe: Einbinden in einen beliebigen Teams-Kanal**

Nun sind alle Voraussetzungen geschaffen, die "Treasure Hunt" in jeden beliebigen Teams-Kanal zu integrieren. Wechsle wieder zu Teams. 

1. Wähle das Teams und den Kanal deiner Wahl oder erstelle ein neues Teams/einen neuen Kanal. 
![Add to Teams](./Screenshots/38_Go-to-Teams.png)
![Add to Teams](./Screenshots/39_Create-new-team.png)

2. Füge über einen neuen Tab Power Apps hinzu
![Add to Teams](./Screenshots/40_Add-as-tab.png)
![Add to Teams](./Screenshots/41_add-power-apps.png)
![Add to Teams](./Screenshots/42_Add-step2.png)

3. Wähle aus den angezeigten Power Apps "Treasure Hunt" aus und bestätige mit Speichern. 
![Add to Teams](./Screenshots/43_add-TreasureHunt.png)

Nun wird die App Treasure Hunt als Registerkarte angezeigt. 

Klicke darauf und wähle dein Spiel aus.

***Lasset die Spiele beginnen***

![Play Treasure Hunt](./Screenshots/44_Play.png)

