We have tested the ability to clone an [ADB Database](#adb-cloning-details) or [Block/Boot Volume](#volume-cloning) from integration01 -> naceoci01.

This operation is only available via the Command Line (CLI).  In order to follow these instructions, you must have experience with setting up the CLI and using multiple profiles.  

ADB was tested with the options for FULL and METADATA as cloning types.  Clones can be created to a different region from the source database.

## Setup Profiles

Follow the [basic instructions](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm) to get the CLI set up.  You should have a section in your configuration for muliple profiles, for example like this:

```
[INTEGRATION01]
user = ocid1.user.oc1..<your OCID for integration01>
tenancy = ocid1.tenancy.oc1..aaaaaaaackopa27emaz4uteg4sseutmk3qq73iyoymttpyjdu34bilvxo3da
fingerprint = <fingerprint>
key_file = ~/.oci/oci_api_key.pem
region = us-ashburn-1

[NACEOCI01]
user=ocid1.user.oc1..<your OCID for naceoci01>
tenancy=ocid1.tenancy.oc1..aaaaaaaaym4bdw2ixry2j5njloudpbmer3hu3epvthxzk4aqzcymk5vfku6q
fingerprint=<fingerprint>
key_file=~/.oci/oci_api_key.pem
region=us-phoenix-1
```

Once this is configured, you can run commands against either tenancy by issuing:

`oci --profile INTEGRATION01 <command> <params>`

The cloning command is issued against the SOURCE tenancy.  The source database should reside in the region that your profile is set up with, or you can change the region at the command line as such:

`oci --profile INTEGRATION01 --region us-phoenix-1 <command> <params>`

## ADB Cloning Details

To perform a clone, you need the following:
* The Source ADB OCID
* Destination Compartment OCID (in new tenancy)
* Database details (DB Name, Display Name, password)
* License model (to match source)
* Storage and Compute count (to match)

Depending on the situation, different parameters may be required, which should be adjusted based on error messages.

A couple examples of making a full clone from `integration01` into `naceoci01` follow:

### Example 1
In this example we clone an ATP Database from Phoenix and cline it to Ashburn in the new tenancy.  

```
oci --profile INTEGRATION01 --region us-ashburn-1 db autonomous-database create-from-clone --clone-type FULL --compartment-id ocid1.compartment.oc1..aaaaaaaazgn5vtlrndakdili7vvsvstsr5p3t7nsm56wummhuk4tb5rgrfda --source-id ocid1.autonomousdatabase.oc1.phx.anyhqljrytsgwayalm46kicuv6t3ignrvpz6ecj33w3xmcips5pyzltisbka --db-name MUSHOP --admin-password *** --data-storage-size-in-gbs 50 --compute-model ECPU --compute-count 2 --display-name MUSHOP-CLONE --license-model BRING_YOUR_OWN_LICENSE --is-auto-scaling-for-storage-enabled FALSE
```

### Example 2

In this example, we take a stopped AJD database from Ashburn and clone it to Phoenix in the new tenancy.  Note here that AJD requires License Included, which is part of the command.

```
oci --region us-phoenix-1 db autonomous-database create-from-clone --clone-type FULL --compartment-id ocid1.compartment.oc1..aaaaaaaazgn5vtlrndakdili7vvsvstsr5p3t7nsm56wummhuk4tb5rgrfda --source-id ocid1.autonomousdatabase.oc1.iad.anuwcljsytsgwayambpodnfdyn7f5gykd6xa7pq2cxs2s4zyuu5z2vr2hkva --db-name ADBJLZ --display-name ADBJLZ-CLONE --admin-password *** --data-storage-size-in-gbs 75 --compute-model ECPU --license-model LICENSE_INCLUDED --compute-count 2
```

### Example 3

In this example, we create a Metadata clone.  

```
oci --region IAD db autonomous-database create-from-clone --clone-type METADATA --compartment-id ocid1.compartment.oc1..aaaaaaaazgn5vtlrndakdili7vvsvstsr5p3t7nsm56wummhuk4tb5rgrfda --source-id ocid1.autonomousdatabase.oc1.iad.anuwcljsytsgwayambpodnfdyn7f5gykd6xa7pq2cxs2s4zyuu5z2vr2hkva --db-name ADBJLZ2 --display-name ADBJLZ2-Metadata --admin-password WW33lcome1##### --data-storage-size-in-gbs 32 --compute-model ECPU --license-model LICENSE_INCLUDED --compute-count 2
```

### After Cloning

Once cloned, the database is a fully independent ADB instance in the new tenancy, and can be manipulated using the OCI Console.  Clone Source will show where the original database came from.

![Clone Source](images/ADB-Clone-Ex1.png)

Additionally, changes to the database can be made once the clone is created.  For example, after cloning the resource allocation can be updated to something new:

![Clone Post](images/ADB-Clone-Post.png)

Data guard standbys to the same or cross-region are done after the clone is complete.

![Clone DG](images/ADB-Clone-DG.png)

## Volume Cloning

Creation of block or boot volume involves cloning from the source. So in the example above, if you intend to clone from source tenancy INTEGRATION01, that is the profile to use.  Additionally, the compartment-id is going to be in the destination tenancy NACEOCI01.

### Example 1 - Block Volume

source-volume-id = OCID of source BLOCK VOLUME
compartment-id = OCID of compartment in DESTINATION tenancy (NACEOCI01)
display-name = name in destination

```
oci --profile INTEGRATION bv volume create --region=us-ashburn-1 --source-volume-id=ocid1.volume.oc1.iad.abuwcljr7ibfdr76ldzm7nk6m6ak7jlawgfolggjysr5h6bkoo7dak7ljapa --compartment-id ocid1.compartment.oc1..aaaaaaaac57hj6kiiz4k3sxbxkkripck2afhybuym5qbend2nxkxfxuqud5a --display-name amit-integration01-oem-server-block
```

### Example 2 - Boot Volume

source-boot-volume-id = OCID of source BOOT VOLUME
compartment-id = OCID of compartment in DESTINATION tenancy (NACEOCI01)
display-name = name in destination

```
oci --profile INTEGRATION bv boot-volume create --region=us-ashburn-1 --source-boot-volume-id=ocid1.bootvolume.oc1.iad.abuwcljrnurfc7uezxujx64pj2c4ulxnwqrmxcial4ouqorrigrcsqb7hl4q --compartment-id ocid1.compartment.oc1..aaaaaaaac57hj6kiiz4k3sxbxkkripck2afhybuym5qbend2nxkxfxuqud5a --display-name amit-integration01-oem-server-boot-volume
```

### Next Steps

Create an instance from the boot volume, from the OCI Console of the destination, the cloned volume.  Attach the block volume as needed.

