## Role of the project administrator

The project administrator is a super-user in the Federated Database project, whose role is to oversee and manage the federated query process. The administrator has `READ` access to consolidated database from all data contributors against which search queries are issued.

## Archiving Current Working Project/Re-consolidating Files From Contributor Databases 

The archival script (sfdb_update_cohorts.py) takes all current files in the working project and copies them into an date/time-labeled archive folder in the archive project. The summaryfile.txt files in all contributor projects will then be copied into the working project into their respective folders. This step ensures that the working project is maintained at an updated state, and should be performed every quarterly.

##
### Working Project Structure

The working folder comprises contributor sub-folders labeled <Institution>_<Cohort_Name> with no special characters in the label, for example, HospitalA_CohortA. Each sub-folder contains a single summary file ("summaryfile.txt") containing the information specific to that cohort.

