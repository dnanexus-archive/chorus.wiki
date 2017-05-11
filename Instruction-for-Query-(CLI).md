The following document walks through the steps for running a query against the CHORUS database through the DNAnexus Software Development Kit (SDK) on the command line (CLI).

### Pre-requisite

CHORUS queries are powered by *DNAnexus*. You need to have a DNAnexus account in order to perform queries.

If you have not agreed to the terms of use, please contact Pauline Ng (ngpc4@gis.a-star.edu.sg) and Jack Ow (owjl@gis.a-star.edu.sg) to agree to the policy of use for CHORUS queries, and an account will be created for you.

You need to install the DNAnexus SDK on the local computer that you will be using. Pre-built binaries are available for a painless installation. More information can be found on the [DNAnexus wiki](https://wiki.dnanexus.com/Downloads#DNAnexus-Platform-SDK).

### Input files

CHORUS requires input files conformant to the VCF specification. VCF files are the typical output of most variant callers (such as GATK, FreeBayes, and ISAAC) and other secondary analysis tools.

You can upload files through the command line, more information can be found on the [DNAnexus wiki](https://wiki.dnanexus.com/Command-Line-Client/Quickstart#Step-4:-Upload-and-manage-your-data).

### Access to the Query app

The CHORUS Query app is open to selected users during the current beta-testing phase. 

To check whether you have access to the **CHORUS Query** app, log in to your DNAnexus account through our CLI tool using the `dx login` command.

Follow the on-screen instructions to log in to your account.

After logging in successfully, issue the following command:

``` shell
dx run app-chorus_query -h
```

If you obtain an error message like the following, you do not have access to the `CHORUS query` app. To request access, please contact Jack Ow (owjl@gis.a-star.edu.sg) and Samantha Zarate (szarate@dnanexus.com). 

``` shell
ResolutionError: Unable to resolve "app-chorus_query" to a data object or folder name in '/'
```

If you have access to the `CHORUS query` app, you will obtain a message describing the app along with its inputs and outputs.

### Running the Query app

Like before, log in to your DNAnexus account and navigate to a project where your input VCFs are stored.

Execute the following command to launch the query app:
```
dx run app-chorus_query -iinput_vcf="<path/to/input/VCF>" -ibuild="hg38" \
                      --folder "<path/to/output/folder>" --yes --brief
```

Here's a bit more explanation on each of the components on this command

```
dx run app-chorus_query: Execute the CHORUS query app
-iinput_vcf: Path (or optimally a file-id) for the input VCF file.
-ibuild: Reference genome build used in generating the input VCF (hg19/hg38).
--folder: Output folder where output files from the app will be uploaded to.
--yes: Suppress interactive prompts.
--brief: Print the job ID of the launched job, without other verbose logging.
```

Once the job is launched, a job-id of the form `job-XXYY` will be printed to the stdout. You can monitor the progress of this job on the command line using the `dx watch` command ([reference](https://wiki.dnanexus.com/Command-Line-Client/Index-of-dx-Commands#watch)).

### Running the Query app in batch

CHORUS queries can be easily batched so that multiple files can be processed in an automated fashion efficiently. Here's an illustration to process multiple VCF files found in the same DNAnexus folder using a shell script.

As before, make sure you have the DNAnexus SDK installed and have logged into your DNAnexus account through `dx login`.

Remember, these files must first be uploaded onto a DNAnexus project. You're operating on files on DNAnexus, and not on your local machine.

``` shell
INPUT_FOLDER="DNAnexus_project_name_or_id:/path/to/input/folder"

# Choose the appropriate build of the input (hg19/hg38)
BUILD="hg38"

# List all vcf files in the $INPUT_FOLDER
# Trigger sgfd_query for each input vcf file
for file in $(dx ls $INPUT_FOLDER "*.vcf"); do
  dx run app-chorus_query -iinput_vcf="$INPUT_FOLDER/$file" -ibuild=$BUILD \
                        --folder "<path/to/output/folder> --yes --brief
done
```

### Troubleshooting

- **Input file format**: Ensure that your input file conforms to the VCF specification, including properly formatted header lines.