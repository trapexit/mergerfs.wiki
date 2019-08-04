# trapexit's (mergerfs' author)

* Core i7 3770s
* 16GB RAM
* Original storage setup:
    * 4 Port ASMedia Technology 106x eSATA PCIE 4x card
    * 4x [ICYCube MB561U3S-4SB R1 Quad Bay enclosure](https://www.icydock.com/goods.php?id=219)
    * Also bought a Sans Digital TR8M6G but it was incompatible with the ASMedia based SATA card I had.
* Current storage setup:
    * LSI SAS 9201-16e
    * 2x [8-bay generic enclosure](https://www.ebay.com/itm/233302167497) (very similar to 8-bay Sans Digital enclosures)
    * Connections via SAS to SATA breakout cables fished through the back. Not elegant but cost effective. SAS SCSI cutout boards are difficult to find and would add $50 to $100 to the cost.
* 10x 8TB Seagate Archival drives (ST8000AS0002)
* 2x 8TB Seagate NAS drives (ST8000VN0022)
* 2x 5TB 15mm 2.5" drives (ST5000LM000)
* All formatted with XFS
  * mkfs.xfs -L 8.0TB-00 -m reflink=1 <device>
* Mounted under a single mergerfs mount

NOTES: The eSATA enclosure setup was easier to manage physically as the enclosures are smaller but the LSI SAS HBA & generic enclosure setup is more reliable, more performant, and actually cost less. Port multipliers tend to behave poorly with different brand controllers (if they work at all). They can perform poorly if a drive is bad leading to the other drives acting as if they have issues leading to a fully hard reset of the computer and enclosure to 'fix'. Port multiplier enclosures, over USB, tend not to support hot swapping and the drives will all be reset if a drive is swapped.