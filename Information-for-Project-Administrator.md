## Role of the Project Administrator

The project administrator is a super-user in the Federated Database project, whose role is to oversee and manage the federated query process. The administrator has, minimally, `VIEW` access privileges to consolidated database from all data contributors against which search queries are issued, `ADMINISTRATOR` privileges to the working project, and `CONTRIBUTE` privileges to the archive project.

Additionally, the project administrator is responsible for managing users who will be granted access to the SGFD Query app. This is done through adding / removing members from the org `org-sgfd_beta`. Note that this org is used for beta testers currently, but may change as we formalize the SGFD process. The administrator's user account should be org admins for these orgs.

The project administrator is associated with the account `user-sgfd_admin`.

## Routine of Updating Cohorts

The most routine job of the project administrator is to update and consolidate cohorts from data contributors for the SGFD project. This may happen at regular intervals, or in an ad-hoc manner. The update process is broken into the following main steps:

**Populate the working project**: pull data from contributor projects into a working project, which will be then used as a resource container for the query app.

To do this, on the command line:

```shell
# Log into the project administrator DNAnexus account
dx login

# Perform update/archival of cohort data using the script included in this repo
# More information can be found in later sections of this wiki
python sfdb_update_cohorts.py -c sfdb_config.yml
```

**Publish an updated query app**: Publish a new version of the SGFD_Query app, which takes a snapshot of the most updated working project.

First, ensure that the `resources` field in the `dxapp.json` file of the SGFD_Query app points to the correct working project ID which should be used to issue the query against.

Next, update the `version` field of the `dxapp.json` file to accurately version the current release:

Lastly, (using the project administrator account), build and publish a new version of the SGFD Query app

```shell
dx build applets/sgfd_query/ --app --publish
```

**Delete older version of the SGFD Query app**: where applicable

```shell
# Replace X.Y.Z with the appropriate version number
dx api app-sgfd_query/X.Y.Z delete '{}'
```

**Continuous Integration and Regression Testing**

This repo has been set up for CI test using [Travis CI](https://travis-ci.org/dxsg/sg_fed_db).

All code push to any branch of repo as well as pull requests (as long as it preserves the `.travis.yml` file), should trigger an automatic build of the regression test on the Travis CI system. 

Currently, the regression test is minimal, and only ensures that the latest version of the `SGFD_Query` app, available in the global namespace, runs successfully to completion on a small VCF file. Of note is that this runs the default version of `SGFD_Query`, which is typically the latest version to be published. It is the project administrator's responsibility to ensure that the default version is the desired version to be tested again.

Future improvements may examine more fine-grained figures of merit.

## User management

To create a new account associated with the `sgfd_beta` org:

```
# Replace CAPITALIZED fields with appropriate values
dx new user --email ABC@XYZ.COM--first FIRST_NAME --last LAST_NAME --username USER_NAME --org org-sgfd_beta --allow-billable-activities
```

To add a member (who has an existing DNAnexus account):

`dx add member org-sgfd_beta user-XYZ --level MEMBER --allow-billable-activities`

To remove a member (who is currently in the SGFD org):

`dx remove member org-sgfd_beta user-XYZ`

## Working Project Structure

The working project comprises contributor sub-folders labeled `Institution_CohortName` with no special characters in the label, for example, HospitalA_CohortA. Each sub-folder contains a single summary file (`summaryfile.txt`) containing the information specific to that cohort.

Example working project:


![](https://cloud.githubusercontent.com/assets/19917616/16533817/485bbb5c-3f90-11e6-9c19-84141bb02c77.png)


## Archive Project Structure

The archive project is a repository to contain all previous versions of the working project. The archive project comprises date/time-labeled folders, each of which contains folders in the working project at the time when the cohort updating script (refer to next section) was run. Each of these folders is labeled `DateFormat_Institution_CohortName`. 

Example archive project:


![](https://cloud.githubusercontent.com/assets/19917616/16533827/572ec214-3f90-11e6-84fc-e4d4316abe2b.png)

## Updating Cohorts (`sfdb_update_cohorts.py`)

The project administrator is responsible for ensuring that the working project is maintained at an updated state; the cohort updating script (`sfdb_update_cohorts.py`) should be run regularly to update the working project with new contributor cohorts. The cohort updating script also requires a complementary YAML config file that contains the DNAnexus project ID information of the archive project, working project, and all contributor projects.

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

During the cohort updating step, all folders in the working project will be copied into a date/time labeled sub-folder in the archive project. All files and folders in working project will then be deleted, and the `summaryfile.txt` files in each contributor cohort (each folder in the contributor project) will then be copied to the working project into their respective cohort-labeled folders. Please note that there can only be one `summaryfile.txt` file per cohort - the cohort updating script will raise a warning if there exists no such file in a cohort.

##### Note:
Due to current DNAnexus platform project rules, each project can only contain at most one copy of each file. Therefore, only `summaryfile.txt` files that do not already exist in the archive project will be archived.
