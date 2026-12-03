

## USER STORY 51638

## 51638 Healthnet Portfolio Transfer to Mediterraneo - Files for Mediterraneo

## Description

For the insured members file, we will continue using the same file format that was previously sent to the former provider. No changes to the fields are required.

For the fees file, a change has been requested in the calculation methodology. At the end of each month, the file should be generated and should include all insured members along with their respective plans. The fee should be calculated based on the rates specified in the OLAS pricing table and then divided by 12 in order to derive the monthly fee amount.  The following fields have been selected as part of the changes to the existing file:

POLICY
PLAN
ISSUE_DATE
CURR_AGE
CXRATE = as is
CAP_FEE = FEE from table / 12
TOTAL FEE= CXRATE * CAP FEE (EXTRA FIELD)


Please find attached the updated fees schedule, along with a sample of the file in its current format (marked with green the above fields). 

Regarding communication with the provider, the agreed transfer method is via SFTP. The implementation and setup will be coordinated with the Application Support team to ensure a smooth and secure exchange of files.

26/11/2026 K . Androni . Τα rates κρατιουνται σε 2 αρχεία . Για τις new καλύψεις gpapadop/HNNEWRATE, gpapadop/HNOLDRATE

program    PQUERIES/COS0116--> PQUERIES/RQOS011601

Να δημιουργηθει νέο προγραμμα που να διαβάζει αρχεία για νέα και παλια rate τα οποια δεν θα εχουν διαιρεθει με το 365 . Τα αρχεία gpapadop/HNNEWRATE, gpapadop/HNOLDRATE εχουν τα rates του excel /365.

Επίσης δεν θα χρειαζεται να ελεγχουμε την πληροφορία απο το αρχείο DSUNG0HP καθώς δεν θέλουμε μονο τα πληρωμένα αλλα ολα τα ενεργες καλύψεις heathnet καθε τελος μήνα.




