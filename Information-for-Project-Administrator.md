## Role of the Project Administrator

The project administrator is a super-user in the Federated Database project, whose role is to oversee and manage the federated query process. The administrator has `READ` access to consolidated database from all data contributors against which search queries are issued.


## Working Project Structure

The working project comprises contributor sub-folders labeled `Institution_CohortName` with no special characters in the label, for example, HospitalA_CohortA. Each sub-folder contains a single summary file (`summaryfile.txt`) containing the information specific to that cohort.

Example working project:


![](https://raw.githubusercontent.com/dxsg/sg_fed_db/admin-roles/screenshots/Screen%20Shot%202016-06-29%20at%203.50.29%20PM.png?token=AS_rMPndxApldF7z8bKZYY8bWu81mVd6ks5XfY6owA%3D%3D)


## Archive Project Structure

The archive project is a repository to contain all previous versions of the working project. The archive project comprises date/time-labeled folders, each of which contains folders in the working project at the time when the archival script was run. Each of these folders is labeled `DateFormat_Institution_CohortName`. 

Example archive project:


![](https://raw.githubusercontent.com/dxsg/sg_fed_db/admin-roles/screenshots/Screen%20Shot%202016-06-29%20at%204.04.18%20PM.png?token=AS_rMLF7MfoL7a7dBVQ0pfI2vIiqVw_Pks5XfY63wA%3D%3D)

## Script to Update Cohorts (`sfdb_update_cohorts.py`)

The project administrator is responsible for ensuring that the working project is maintained at an updated state; the archiving script (`sfdb_update_cohorts.py`) should be run at least once per quarter to update the working project with new contributor cohorts. The archiving script also requires a complementary YAML config file that contains the DNAnexus project ID information of the archive project, working project, and all contributor projects.

Example YAML config file:

<pre>
working_project: 'project-BxjkyJ00jFZ40P5vk4X8yY9V'
archive_project: 'project-Bxjkybj0498355qGZJyB1BqJ'
contributors: {
    'TTSH': 'project-BxfgGP00gZ5XvPK6q5bbZ3y5',
    'PRISM': 'project-BxfgGY80fpjXvPK6q5bbZ3z0'
}
</pre>

Script Usage:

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
