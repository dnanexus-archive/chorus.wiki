The following document walks through the steps for running a query against the SG Federated Database (SGFD) through the DNAnexus web user interface (web UI).

### Pre-requisite

SGFD queries are powered by *DNAnexus*. You need to have a DNAnexus account in order to perform queries. You can register for a trial account here: https://platform.dnanexus.com/signmeup

### Input files

SGFD requires input files conformant to the VCF specification. VCF files are the typical output of most variant callers (such as GATK, FreeBayes, and ISAAC) and other secondary analysis tools.

You can upload files through the DNAnexus web UI, more information can be found on the [DNAnexus wiki](https://wiki.dnanexus.com/UI/Add-Data).

### Access to the Query app

The SGFD Query app is open to selected users during the current beta-testing phase. 

To check whether you have access to the **SGFD_Query** app, log in to your DNAnexus account through our [login page](https://platform.dnanexus.com/); navigate to any project or create a new project.

Once you're situated in a project, click the green **Start Analysis** button (red box below).
![start_analysis](https://cloud.githubusercontent.com/assets/13123683/16968228/59ea7058-4dc2-11e6-8d3c-5e81780fed2f.png)

A pop-up list of available tools will appear. Type "SG Federated Database Query" (or a substring of it) in the search box to check that **"SG Federated Database Query"** is found within the list of apps you have access to. 

If you don't see an app of this name, you may not have access to this app at the moment. To request access, please contact Jack Ow (owjl@gis.a-star.edu.sg) and Yifei Men (ymen@dnanexus.com). 

### Running the Query app

Like before, log in to your DNAnexus account and navigate to a project where your input VCFs are stored.

Click the green **Start Analysis** button, a pop-up list of available tools will appear. Select the **"SG Federated Database Query"** app by clicking on it.

A "Run Analysis" dialogue will appear. In this dialogue, a row represents an executable tool, whereby input files are listed on the left and output files are listed on the right.

Click on the "input VCF" box to select the input VCF file that you want to issue the SGFD query against. You can browse the current project you're in or select a file found in another project you have access to.

Click on the "gear" icon to view additional options and parameters of the **SG Federated Database Query** app. Of special interest is the option **build**, which specifies the **reference genome build** used to produce the input VCF. Currently, `hg19` and `hg38` are available build options, and these 2 builds are supported by all cohorts in SGFD. (Note that `hg19` is also known as `GrCh37` and `hg38` is also known as `GrCh38`; the query app will automatically handle the addition/removal of `chr` from chromosome names).

Click **Workflow Action** > **Set Output Folder** to redirect the output file to a specific folder in the project.

Click on **Run as Analysis** to launch the query.

You can monitor the progress of the query in the **Monitor** tab of the project. 

In the monitored job page, you can quickly navigate to the input and output files using links provided in the bottom half of the page.


### Troubleshooting

- **Input file format**: Ensure that your input file conforms to the VCF specification, including properly formatted header lines.