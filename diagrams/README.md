Level-0 DFD: swapped process numbers 3.0 and 4.0.

==================================================================
DIAGRAM 1 : 01_context
==================================================================
@startuml
title Context Diagram - AI-Based Hospital Bed & Resource Optimization System
left to right direction
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam ArrowColor #1F3864
skinparam ArrowFontSize 11
skinparam nodesep 45
skinparam ranksep 150
hide stereotype
skinparam rectangle {
  BackgroundColor<<entity>> #D9E2F3
  BorderColor<<entity>> #1F3864
  RoundCorner<<entity>> 0
  BackgroundColor<<process>> #FFFFFF
  BorderColor<<process>> #1F3864
  RoundCorner<<process>> 40
}

rectangle "ADMISSION / RECEPTION\nSTAFF" as RECEP <<entity>>
rectangle "BED MANAGER" as BM <<entity>>
rectangle "DOCTOR" as DOC <<entity>>
rectangle "AI MODULE" as AI <<entity>>

rectangle "**0**\n--\nHospital Bed & Resource\nOptimization System" as SYS <<process>>

rectangle "HOSPITAL\nADMINISTRATOR" as ADMIN <<entity>>
rectangle "NURSE" as NUR <<entity>>
rectangle "HOUSEKEEPING\nSTAFF" as HK <<entity>>

RECEP --> SYS : Patient Details\nAdmission Request
SYS --> RECEP : Registration Confirmation\nAdmission Status

BM --> SYS : Allocation Decision\nOT Booking Request
SYS --> BM : Bed Availability\nRecommended Bed\nBed & Admission Alert\nOT Booking Result

DOC --> SYS : Transfer Request\nDischarge Order
SYS --> DOC : Stay Status

AI --> SYS : Recommendation &\nPrediction Results
SYS --> AI : Patient, Bed &\nHistory Data

ADMIN --> SYS : Account Details\nWard & Bed Setup\nResource Setup\nReport Request
SYS --> ADMIN : Account Confirmation\nCapacity Alert\nReports

NUR --> SYS : Placement Confirmation
SYS --> NUR : Admission, Transfer &\nDischarge Notice

HK --> SYS : Bed Ready Status
SYS --> HK : Cleaning Task Notice
@enduml


==================================================================
DIAGRAM 2 : 02_dfd_level0
==================================================================
@startuml
title Level-0 DFD - AI-Based Hospital Bed & Resource Optimization System
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam ArrowColor #1F3864
skinparam ArrowFontSize 10
skinparam nodesep 35
skinparam ranksep 60
hide stereotype
skinparam rectangle {
  BackgroundColor<<entity>> #D9E2F3
  BorderColor<<entity>> #1F3864
  RoundCorner<<entity>> 0
  BackgroundColor<<process>> #FFFFFF
  BorderColor<<process>> #1F3864
  RoundCorner<<process>> 35
  BackgroundColor<<store>> #FFF2CC
  BorderColor<<store>> #7F6000
  RoundCorner<<store>> 0
}

' ---------- External entities (duplicates carry the corner mark) ----------
rectangle "HOSPITAL\nADMINISTRATOR" as ADMIN <<entity>>
rectangle "ADMISSION / RECEPTION\nSTAFF" as RECEP <<entity>>
rectangle "BED MANAGER" as BM <<entity>>
rectangle "AI MODULE" as AI <<entity>>
rectangle "DOCTOR" as DOC <<entity>>
rectangle "NURSE" as NUR <<entity>>
rectangle "HOUSEKEEPING\nSTAFF" as HK <<entity>>
rectangle "HOSPITAL\nADMINISTRATOR ◢" as ADMIN2 <<entity>>
rectangle "BED MANAGER ◢" as BM2 <<entity>>
rectangle "BED MANAGER ◢" as BM3 <<entity>>
rectangle "NURSE ◢" as NUR2 <<entity>>
rectangle "HOUSEKEEPING\nSTAFF ◢" as HK2 <<entity>>
rectangle "HOSPITAL\nADMINISTRATOR ◢" as ADMIN3 <<entity>>
rectangle "ADMISSION / RECEPTION\nSTAFF ◢" as RECEP2 <<entity>>

' ---------- Processes ----------
rectangle "**1.0**\n--\nManage Users\n& Setup" as P1 <<process>>
rectangle "**2.0**\n--\nRegister Patient &\nAdmission Request" as P2 <<process>>
rectangle "**4.0**\n--\nAllocate & Track\nBeds" as P4 <<process>>
rectangle "**3.0**\n--\nGenerate AI Bed\nRecommendations &\nPredictions" as P3 <<process>>
rectangle "**5.0**\n--\nManage Resources\n& OT Schedule" as P5 <<process>>
rectangle "**6.0**\n--\nProcess Transfer\n& Discharge" as P6 <<process>>
rectangle "**7.0**\n--\nSend Alerts &\nNotifications" as P7 <<process>>
rectangle "**8.0**\n--\nProduce Reports" as P8 <<process>>

' ---------- Data stores ----------
rectangle "D1 | User File" as D1 <<store>>
rectangle "D2 | Patient File" as D2 <<store>>
rectangle "D3 | Admission Request File" as D3 <<store>>
rectangle "D4 | Bed File" as D4 <<store>>
rectangle "D5 | Resource File" as D5 <<store>>
rectangle "D6 | Stay History File" as D6 <<store>>
rectangle "D7 | Prediction File" as D7 <<store>>

' ===== 1.0 =====
ADMIN -right-> P1 : Account Details\nWard & Bed Setup\nResource Setup
P1 -up-> ADMIN : Account Confirmation
P1 -down-> D1 : User Record
D1 -up-> P1 : Credentials
P1 -down-> D4 : Bed Setup Record
P1 -down-> D5 : Resource Setup Record

' ===== 2.0 =====
RECEP -right-> P2 : Patient Details\nAdmission Request
P2 -up-> RECEP : Registration Confirmation
P2 -down-> D2 : Patient Record
D2 -up-> P2 : Existing Patient Record
P2 -down-> D3 : Admission Record

' ===== 4.0 =====
BM -down-> P4 : Allocation Decision
P4 -up-> BM : Bed Availability\nRecommended Bed
NUR -down-> P4 : Placement Confirmation
HK -down-> P4 : Bed Ready Status
P4 -up-> RECEP2 : Admission Status
D3 -down-> P4 : Pending Admission\nRequest
D4 -up-> P4 : Bed Records
P4 -down-> D4 : Bed Status Update
P4 -down-> D3 : Allocation Update
P3 -left-> P4 : Bed Recommendation

' ===== 3.0 =====
D3 -down-> P3 : Admission Request\nData
D4 -down-> P3 : Bed Data
D6 -down-> P3 : Historical Stay Data
P3 -right-> AI : Patient, Bed &\nHistory Data
AI -left-> P3 : Recommendation &\nPrediction Results
P3 -down-> D7 : Prediction Record

' ===== 5.0 =====
BM3 -down-> P5 : OT Booking Request
P5 -up-> BM3 : OT Booking Result
P5 -down-> D5 : Resource Update
D5 -up-> P5 : Resource Records

' ===== 6.0 =====
DOC -down-> P6 : Transfer Request\nDischarge Order
P6 -up-> DOC : Stay Status
D4 -down-> P6 : Bed & Patient\nAssignment
P6 -down-> D4 : Bed Release Update
P6 -down-> D3 : Transfer Request Record
P6 -down-> D5 : Resource Release Update
P6 -down-> D6 : Stay History Record

' ===== 7.0 =====
P4 -down-> P7 : Bed Event
P3 -down-> P7 : Overcapacity Risk
P6 -down-> P7 : Discharge Event
D4 -down-> P7 : Occupancy Data
P7 -down-> ADMIN2 : Capacity Alert
P7 -down-> BM2 : Bed & Admission\nAlert
P7 -down-> NUR2 : Admission, Transfer &\nDischarge Notice
P7 -down-> HK2 : Cleaning Task\nNotice

' ===== 8.0 =====
ADMIN3 -down-> P8 : Report Request
P8 -up-> ADMIN3 : Reports
D4 -down-> P8 : Occupancy Data
D6 -down-> P8 : Stay History Data
D5 -down-> P8 : Utilization Data
D7 -down-> P8 : Prediction Data
@enduml


==================================================================
DIAGRAM 3 : 03_dfd_level1
==================================================================
@startuml
title Level-1 DFD for Process 4.0 - Allocate & Track Beds
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam ArrowColor #1F3864
skinparam ArrowFontSize 10
skinparam nodesep 40
skinparam ranksep 70
hide stereotype
skinparam rectangle {
  BackgroundColor<<entity>> #D9E2F3
  BorderColor<<entity>> #1F3864
  RoundCorner<<entity>> 0
  BackgroundColor<<process>> #FFFFFF
  BorderColor<<process>> #1F3864
  RoundCorner<<process>> 35
  BackgroundColor<<store>> #FFF2CC
  BorderColor<<store>> #7F6000
  RoundCorner<<store>> 0
  BackgroundColor<<ext>> #EDEDED
  BorderColor<<ext>> #7F7F7F
  RoundCorner<<ext>> 35
}

rectangle "BED MANAGER" as BM <<entity>>
rectangle "NURSE" as NUR <<entity>>
rectangle "HOUSEKEEPING\nSTAFF" as HK <<entity>>
rectangle "ADMISSION / RECEPTION\nSTAFF" as RECEP <<entity>>
rectangle "(3.0)\nGenerate AI Bed\nRecommendations" as P4 <<ext>>
rectangle "(7.0)\nSend Alerts &\nNotifications" as P7 <<ext>>

rectangle "**4.1**\n--\nDisplay Bed Availability\n& Recommendation" as P41 <<process>>
rectangle "**4.2**\n--\nAllocate Bed" as P42 <<process>>
rectangle "**4.3**\n--\nConfirm Patient\nPlacement" as P43 <<process>>
rectangle "**4.4**\n--\nRelease Cleaned Bed" as P44 <<process>>

rectangle "D3 | Admission Request File" as D3 <<store>>
rectangle "D4 | Bed File" as D4 <<store>>

' 4.1
D4 -down-> P41 : Bed Records
D3 -down-> P41 : Pending Admission\nRequest
P4 -right-> P41 : Bed Recommendation
P41 -up-> BM : Bed Availability\nRecommended Bed

' 4.2
BM -down-> P42 : Allocation Decision
D4 -down-> P42 : Bed Records
P42 -down-> D4 : Bed Status Update
P42 -down-> D3 : Allocation Update
P42 -up-> RECEP : Admission Status
P42 -down-> P7 : Bed Event

' 4.3
NUR -down-> P43 : Placement Confirmation
P43 -down-> D4 : Bed Status Update

' 4.4
HK -down-> P44 : Bed Ready Status
P44 -down-> D4 : Bed Status Update
P44 -down-> P7 : Bed Event
@enduml


==================================================================
DIAGRAM 4 : 04_sequence_admission
==================================================================
@startuml
title Sequence Diagram - Admit Patient and Allocate Bed (AI-assisted)\nFR-06 to FR-10, FR-14 to FR-16, FR-19, FR-23, FR-24, FR-38
skinparam shadowing false
skinparam defaultFontName Arial
skinparam SequenceMessageAlignment center
skinparam ParticipantPadding 12
skinparam sequence {
  LifeLineBorderColor #1F3864
  ParticipantBorderColor #1F3864
  ParticipantBackgroundColor #FFFFFF
  ActorBorderColor #1F3864
  ArrowColor #1F3864
}
autonumber "<b>0"
hide footbox

actor "Admission\nStaff" as STAFF
participant "__ac:AdmissionController__" as AC
participant "__pr:PatientRecord__" as PR
participant "__bc:BedController__" as BC
participant "__ai:AIModule__" as AI
actor "Bed Manager" as BM
participant "__b:Bed__" as B
participant "__ns:NotificationService__" as NS
actor "Nurse" as NUR

STAFF -> AC : registerPatient(details)
activate AC
AC -> PR : save(details)
activate PR
PR --> AC : patientId
deactivate PR
AC --> STAFF : registrationConfirmation(patientId)

STAFF -> AC : createAdmissionRequest(patientId, type,\ndiagnosis, careLevel, expectedLOS, specialNeeds)
AC -> AC : validateRequest()
AC -> BC : requestBed(requestId)
deactivate AC
activate BC
BC -> AI : recommendBed(request, bedData)
activate AI
AI --> BC : rankedBeds(bedId, reasons)
deactivate AI
BC -> BM : showRecommendation(bedId, reasons)
BM -> BC : decide(accept / override, bedId)

alt bed is Available
  BC -> B : allocate(patientId)
  activate B
  B --> BC : status = Occupied
  deactivate B
  BC -> NS : notify(ward, newAdmission)
  activate NS
  NS -> NUR : newAdmissionNotice(patient, bed)
  deactivate NS
  NUR -> BC : confirmPlacement(bedId)
  BC --> STAFF : admissionStatus(Admitted)
else bed not Available
  BC --> BM : error(bedNotAvailable)
  BC -> NS : notify(bedManager, noBedAlert)
  BC --> STAFF : admissionStatus(Waitlisted)
end
deactivate BC
@enduml


==================================================================
DIAGRAM 5 : 05_sequence_discharge
==================================================================
@startuml
title Sequence Diagram - Discharge Patient and Release Bed\nFR-17, FR-18, FR-28, FR-33 to FR-35, FR-36, FR-39
skinparam shadowing false
skinparam defaultFontName Arial
skinparam SequenceMessageAlignment center
skinparam ParticipantPadding 12
skinparam sequence {
  LifeLineBorderColor #1F3864
  ParticipantBorderColor #1F3864
  ParticipantBackgroundColor #FFFFFF
  ActorBorderColor #1F3864
  ArrowColor #1F3864
}
autonumber "<b>0"
hide footbox

actor "Doctor" as DOC
participant "__dc:DischargeController__" as DC
participant "__s:PatientStay__" as S
participant "__b:Bed__" as B
participant "__rm:ResourceManager__" as RM
participant "__ns:NotificationService__" as NS
actor "Housekeeping\nStaff" as HK
actor "Bed Manager" as BM

DOC -> DC : initiateDischarge(patientId, summary)
activate DC
DC -> S : closeStay(dischargeTime, summary)
activate S
S --> DC : stayHistoryId
deactivate S
DC -> B : release(bedId)
activate B
B --> DC : status = Cleaning
deactivate B
DC -> RM : releaseResources(patientId)
activate RM
RM --> DC : resourcesReleased
deactivate RM
DC -> NS : notify(housekeeping, cleaningTask)
activate NS
NS -> HK : cleaningTaskNotice(bedId)
deactivate NS
DC --> DOC : dischargeConfirmed()
deactivate DC

HK -> B : markReady(bedId)
activate B
B --> HK : status = Available
B -> NS : notify(bedManager, bedAvailable)
deactivate B
activate NS
NS -> BM : bedAvailableNotice(bedId)
deactivate NS

loop every check interval while bed is in Cleaning
  NS -> B : getStatus(bedId)
  alt Cleaning time exceeds limit
    NS -> BM : delayedCleaningAlert(bedId)
  end
end
@enduml


==================================================================
DIAGRAM 6 : 06_state_bed
==================================================================
@startuml
title State Diagram - Bed Lifecycle (FR-13, FR-15 to FR-18)
skinparam shadowing false
skinparam defaultFontName Arial
skinparam roundCorner 25
skinparam ArrowColor #1F3864
skinparam state {
  BackgroundColor #FFFFFF
  BorderColor #1F3864
}
hide empty description

[*] --> Available : bedRegistered / createBedRecord

state Available
state Reserved
state Occupied
state Cleaning
state "Under Maintenance" as Maint

Occupied : do / track length of stay
Cleaning : entry / notify housekeeping
Cleaning : do / clean bed
Cleaning : exit / notify bed manager
Maint : entry / block allocation
Maint : exit / allow allocation

Available --> Reserved : reserve(patientId)\n[bed Available]
Reserved --> Available : cancelReservation /\nclear reservation
Available --> Occupied : allocate(patientId)\n[bed Available]
Reserved --> Occupied : allocate(patientId)\n[reserved for this patient]
Occupied --> Cleaning : dischargeOrTransferOut\n/ mark Cleaning
Cleaning --> Available : markReady\n[cleaning complete]
Available --> Maint : reportFault
Cleaning --> Maint : reportFault
Maint --> Available : maintenanceDone
Maint --> [*] : decommissionBed
@enduml


==================================================================
DIAGRAM 7 : 07_statemachine_admission
==================================================================
@startuml
title State Machine Diagram - Patient Admission Lifecycle (FR-08 to FR-11, FR-24, FR-32 to FR-35)
skinparam shadowing false
skinparam defaultFontName Arial
skinparam roundCorner 25
skinparam ArrowColor #1F3864
skinparam state {
  BackgroundColor #FFFFFF
  BorderColor #1F3864
}
hide empty description

[*] --> Pending : createAdmissionRequest

state "Pending Admission" as Pending {
  [*] --> Requested
  state Requested
  state "Bed Recommended" as Recommended
  state Waitlisted
  Waitlisted : entry / raise no-bed alert

  Requested --> Recommended : requestRecommendation\n[suitable bed found]
  Requested --> Waitlisted : requestRecommendation\n[no bed available]
  Waitlisted --> Recommended : bedBecomesAvailable
}

state "Bed Allocated" as Allocated
Allocated : entry / mark bed Occupied
Allocated : entry / notify ward nurse

state Admitted {
  [*] --> UnderCare
  state "Under Care" as UnderCare
  state "Transfer Pending" as TransferPending
  state "Discharge Ordered" as DischargeOrdered

  UnderCare --> TransferPending : requestTransfer
  TransferPending --> UnderCare : transferComplete /\nreassign bed
  UnderCare --> DischargeOrdered : initiateDischarge\n[doctor authorised]
}
Admitted : entry / start stay history
Admitted : exit / save stay history

state Discharged
Discharged : entry / release bed and resources
Discharged : entry / mark bed Cleaning

state Cancelled
Cancelled : entry / release reservation

Recommended --> Allocated : acceptOrOverride\n[bed Available]
Allocated --> Admitted : confirmPlacement
DischargeOrdered --> Discharged : dischargeConfirmed
Pending --> Cancelled : cancelRequest
Discharged --> [*]
Cancelled --> [*]
@enduml


==================================================================
DIAGRAM 8 : 08_architecture_layered
==================================================================
@startuml
title Layered Architecture - AI-Based Hospital Bed & Resource Optimization System
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ArrowColor #1F3864
skinparam ArrowFontSize 12
skinparam rectangle {
  RoundCorner 8
}
skinparam nodesep 14
skinparam ranksep 40

rectangle "PRESENTATION LAYER  (Web Browser Interface, one view per role)" as L1 #DDEBF7 {
  rectangle "Admin\nDashboard" as V1
  rectangle "Bed Manager\nConsole" as V2
  rectangle "Admission\nDesk" as V3
  rectangle "Doctor\nView" as V4
  rectangle "Nurse\nView" as V5
  rectangle "Housekeeping\nView" as V6
}

rectangle "BUSINESS LOGIC LAYER  (Services)" as L2 #E2EFDA {
  rectangle "User & Access\nManager" as B1
  rectangle "Admission\nManager" as B2
  rectangle "Bed Allocation\nService" as B3
  rectangle "Resource & OT\nManager" as B4
  rectangle "Transfer & Discharge\nManager" as B5
  rectangle "Alert & Notification\nService" as B6
  rectangle "Report\nGenerator" as B7
  rectangle "AI Prediction Service\n(advisory only)" as B8 #FCE4D6
}

rectangle "DATA ACCESS LAYER  (Repositories)" as L3 #FFF2CC {
  rectangle "User\nRepository" as R1
  rectangle "Patient / Admission\nRepository" as R2
  rectangle "Bed / Ward\nRepository" as R3
  rectangle "Resource\nRepository" as R4
  rectangle "Stay History\nRepository" as R5
  rectangle "Prediction\nRepository" as R6
  rectangle "Audit Log\nRepository" as R7
}

rectangle "DATABASE LAYER  (SQL database with daily backup)" as L4 #E4DFEC {
  rectangle "User DB" as DB1
  rectangle "Patient &\nAdmission DB" as DB2
  rectangle "Bed & Ward DB" as DB3
  rectangle "Resource DB" as DB4
  rectangle "History &\nPrediction DB" as DB5
  rectangle "Audit Log DB" as DB6
}

' keep items in one row per layer
V1 -[hidden]right-> V2
V2 -[hidden]right-> V3
V3 -[hidden]right-> V4
V4 -[hidden]right-> V5
V5 -[hidden]right-> V6
B1 -[hidden]right-> B2
B2 -[hidden]right-> B3
B3 -[hidden]right-> B4
B4 -[hidden]right-> B5
B5 -[hidden]right-> B6
B6 -[hidden]right-> B7
B7 -[hidden]right-> B8
R1 -[hidden]right-> R2
R2 -[hidden]right-> R3
R3 -[hidden]right-> R4
R4 -[hidden]right-> R5
R5 -[hidden]right-> R6
R6 -[hidden]right-> R7
DB1 -[hidden]right-> DB2
DB2 -[hidden]right-> DB3
DB3 -[hidden]right-> DB4
DB4 -[hidden]right-> DB5
DB5 -[hidden]right-> DB6

' stack the layers
V3 -[hidden]down-> B3
B3 -[hidden]down-> R3
R3 -[hidden]down-> DB3

L1 -down-> L2 : requests
L2 -down-> L3 : data operations
L3 -down-> L4 : SQL queries
@enduml


==================================================================
DIAGRAM 9 : 09_architecture_mvc
==================================================================
@startuml
title MVC Pattern - Bed Allocation Example
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ArrowColor #1F3864
skinparam rectangle {
  RoundCorner 15
  FontStyle bold
}
skinparam nodesep 90
skinparam ranksep 90

rectangle "MODEL\nBed, Patient, Admission Request,\nResource, Stay History\n(data and business logic)" as M #F4B183
rectangle "CONTROLLER\nAdmissionController, BedController,\nDischargeController, ResourceController\n(handles user input)" as C #9DC3E6
rectangle "VIEW\nBed Manager Console, Admission Desk,\nNurse View, Admin Dashboard\n(shows information)" as V #A9D18E

V -right-> C : User Action\n(e.g. Allocate Bed)
C -left-> V : Update\n(select view)
C -down-> M : Update\n(change bed / patient data)
M -up-> C : Notify\n(data changed)
@enduml


