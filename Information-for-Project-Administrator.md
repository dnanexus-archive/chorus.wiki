## Role of the project administrator

The project administrator is a super-user in the Federated Database project, whose role is to oversee and manage the federated query process. The administrator has `READ` access to consolidated database from all data contributors against which search queries are issued.

## Contributor project structure

Each contributor project represents an institution, and each folder in the project represents a cohort for that institution. Each cohort folder has to contain a single summary file (`summaryfile.txt`) and may contain other relevant files.

Example contributor project:


![](https://raw.githubusercontent.com/dxsg/sg_fed_db/admin-roles/screenshots/Screen%20Shot%202016-06-29%20at%204.52.38%20PM.png?token=AS_rMA1R8Djqwqjyw2_fgu4qLIyphRlwks5XfZn3wA%3D%3D)


## Working project structure

The working project comprises contributor sub-folders labeled `Institution_CohortName` with no special characters in the label, for example, HospitalA_CohortA. Each sub-folder contains a single summary file (`summaryfile.txt`) containing the information specific to that cohort.

Example working project:


![](https://raw.githubusercontent.com/dxsg/sg_fed_db/admin-roles/screenshots/Screen%20Shot%202016-06-29%20at%203.50.29%20PM.png?token=AS_rMPndxApldF7z8bKZYY8bWu81mVd6ks5XfY6owA%3D%3D)


## Archive project structure

The archive project is a repository to contain all previous versions of the working project. The archive project comprises date/time-labeled folders, each of which contains folders in the working project at the time when the archival script was run. Each of these folders is labeled `DateFormat_Institution_CohortName`. 

Example archive project:


![](https://raw.githubusercontent.com/dxsg/sg_fed_db/admin-roles/screenshots/Screen%20Shot%202016-06-29%20at%204.04.18%20PM.png?token=AS_rMLF7MfoL7a7dBVQ0pfI2vIiqVw_Pks5XfY63wA%3D%3D)

## Archiving script (`sfdb_update_cohorts.py`)

The project administrator is responsible for ensuring that the working project is maintained at an updated state; the archiving script (`sfdb_update_cohorts.py`) should be run at least once per quarter to update the working project with new contributor cohorts. The archiving script also requires a complementary YAML config file that contains the DNAnexus project ID information of the archive project, working project, and all contributor projects.

Example YAML config file:

![](https://raw.githubusercontent.com/dxsg/sg_fed_db/admin-roles/screenshots/Screen%20Shot%202016-06-29%20at%204.23.03%20PM.png?token=AS_rMH6j4uQ7EsrHH4cbH4CKTwP3Hivhks5XfZL7wA%3D%3D)


Usage:

<pre>
sfdb_update_cohorts.py --config=[path]
</pre>

Example:
<pre>
python sfdb_update_cohorts.py --config=sfdb_config.yml 
</pre>

During the archival step, all folders in the working project will be copied into a date/time labeled sub-folder in the archive project. All files and folders in working project will then be deleted, and the `summaryfile.txt` files in each contributor cohort (each folder in the contributor project) will then be copied to the working project into their respective cohort-labeled folders. Please note that there can only be one `summaryfile.txt` file per cohort - the archiving script will raise an error if there either exists no or more than 1 such files in a cohort.

##### Note:
Due to current DNAnexus platform project rules, each project can only contain at most one copy of each file. Therefore, only `summaryfile.txt` files that do not already exist in the archive project will be archived.
