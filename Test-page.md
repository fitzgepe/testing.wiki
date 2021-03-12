Welcome to the testing wiki!
This page uses content directly from the Biostar Handbook by Istvan Albert.

Remember to activate the bioinformatics environment and create a directory for today's work. 
```
conda activate bioinfo
mkdir blast
cd blast
```
## What is BLAST? Basic Local Alignment Search Tool

* Primary purpose of BLAST is to search a collection of target sequences that match a query sequence.

* See the BLAST interface at [NCBI](https://blast.ncbi.nlm.nih.gov/Blast.cgi)

* BLAST tools (blastn, blastp, blastx, tblastn, tblastx and more)

* Each tool can be further customized with flags (options) such as "-task". 

* If a task is not specified at the command line, BLAST will run with defaults settings. 


## Fundamental concepts of BLAST

1. A search may take place in nucleotide space, protein space or translated spaces where nucleotides are translated into proteins.
2. Searches may implement search “strategies”: optimizations to a specific task. 
3. Different search strategies will produce different alignments.
4. Searches use alignments that rely on scoring matrices

BLAST for pairwise alignments (aligning two sequences to one another). 

How similar are these sequences?
```

**The Ebola nucleoprotein in the 1997 strain**

efetch -db protein -id AAD14590 --format fasta > AAD14590.fa

**The Ebola nucleoprotein in the 2018 strain**


efetch -db protein -id ARG44037 --format fasta > ARG44037.fa

### Run a pairwise BLAST alignment

blastp -query AAD14590.fa -subject ARG44037.fa`
```
Here are the results printed to the screen.

```
BLASTP 2.9.0+

Reference: Stephen F. Altschul, Thomas L. Madden, Alejandro A.
Schaffer, Jinghui Zhang, Zheng Zhang, Webb Miller, and David J.
Lipman (1997), "Gapped BLAST and PSI-BLAST: a new generation of
protein database search programs", Nucleic Acids Res. 25:3389-3402

Reference for composition-based statistics: Alejandro A. Schaffer,
L. Aravind, Thomas L. Madden, Sergei Shavirin, John L. Spouge, Yuri
I. Wolf, Eugene V. Koonin, and Stephen F. Altschul (2001),
"Improving the accuracy of PSI-BLAST protein database searches with
composition-based statistics and other refinements", Nucleic Acids
Res. 29:2994-3005.


Database: User specified sequence set (Input: ARG44037).
           1 sequences; 739 total letters


Query= AAD14590.1 nucleoprotein [Ebola virus - Mayinga, Zaire, 1976]

Length=739
                                                                      Score        E
Sequences producing significant alignments:                          (Bits)     Value

ARG44037.1 nucleoprotein [Ebola virus]                                1512       0.0  


> ARG44037.1 nucleoprotein [Ebola virus]
Length=739

 Score = 1512 bits (3915),  Expect = 0.0, Method: Compositional matrix adjust.
Identities = 728/739 (99%), Positives = 730/739 (99%), Gaps = 0/739 (0%)

Query  1    MDSRPQKIWMAPSLTESDMDYHKILTAGLSVQQGIVRQRVIPVYQVNNLEEICQLIIQAF  60
            MDSRPQK+WM PSLTESDMDYHKILTAGLSVQQGIVRQRVIPVYQVNNLEEICQLIIQAF
Sbjct  1    MDSRPQKVWMTPSLTESDMDYHKILTAGLSVQQGIVRQRVIPVYQVNNLEEICQLIIQAF  60

Query  61   EAGVDFQESADSFLLMLCLHHAYQGDYKLFLESGAVKYLEGHGFRFEVKKRDGVKRLEEL  120
            EAGVDFQESADSFLLMLCLHHAYQGD+KLFLESGAVKYLEGHGFRFEVKKRDGVKRLEEL
Sbjct  61   EAGVDFQESADSFLLMLCLHHAYQGDHKLFLESGAVKYLEGHGFRFEVKKRDGVKRLEEL  120

Query  121  LPAVSSGKNIKRTLAAMPEEETTEANAGQFLSFASLFLPKLVVGEKACLEKVQRQIQVHA  180
            LPAVSSGKNIKRTLAAMPEEETTEANAGQFLSFASLFLPKLVVGEKACLEKVQRQIQVHA
Sbjct  121  LPAVSSGKNIKRTLAAMPEEETTEANAGQFLSFASLFLPKLVVGEKACLEKVQRQIQVHA  180

Query  181  EQGLIQYPTAWQSVGHMMVIFRLMRTNFLIKFLLIHQGMHMVAGHDANDAVISNSVAQAR  240
            EQGLIQYPTAWQSVGHMMVIFRLMRTNFLIKFLLIHQGMHMVAGHDANDAVISNSVAQAR
Sbjct  181  EQGLIQYPTAWQSVGHMMVIFRLMRTNFLIKFLLIHQGMHMVAGHDANDAVISNSVAQAR  240

Query  241  FSGLLIVKTVLDHILQKTERGVRLHPLARTAKVKNEVNSFKAALSSLAKHGEYAPFARLL  300
            FSGLLIVKTVLDHILQKTERGVRLHPLARTAKVKNEVNSFKAALSSLAKHGEYAPFARLL
Sbjct  241  FSGLLIVKTVLDHILQKTERGVRLHPLARTAKVKNEVNSFKAALSSLAKHGEYAPFARLL  300

Query  301  NLSGVNNLEHGLFPQLSAIALGVATAHGSTLAGVNVGEQYQQLREAATEAEKQLQQYAES  360
            NLSGVNNLEHGLFPQLSAIALGVATAHGSTLAGVNVGEQYQQLREAATEAEKQLQQYAES
Sbjct  301  NLSGVNNLEHGLFPQLSAIALGVATAHGSTLAGVNVGEQYQQLREAATEAEKQLQQYAES  360

Query  361  RELDHLGLDDQEKKILMNFHQKKNEISFQQTNAMVTLRKERLAKLTEAITAASLPKTSGH  420
            RELDHLGLDDQEKKILMNFHQKKNEISFQQTNAMVTLRKERLAKLTEAITAASLPKTSG 
Sbjct  361  RELDHLGLDDQEKKILMNFHQKKNEISFQQTNAMVTLRKERLAKLTEAITAASLPKTSGP  420

Query  421  YDDDDDIPFPGPINDDDNPGHQDDDPTDSQDTTIPDVVVDPDDGSYGEYQSYSENGMNAP  480
            YDDDDDIPFPGPINDDDNPGHQDDDPTDSQDTTIPDVVVDPDDGSYGEYQSYSENGMNAP
Sbjct  421  YDDDDDIPFPGPINDDDNPGHQDDDPTDSQDTTIPDVVVDPDDGSYGEYQSYSENGMNAP  480

Query  481  DDLVLFDLDEDDEDTKPVPNRSTKGGQQKNSQKGQHIEGRQTQSRPIQNVPGPHRTIHHA  540
            DDLVLFDLDEDDEDTKPVPNR TKGGQQKNSQKGQH EGRQTQSRP QNVPGP RTIHHA
Sbjct  481  DDLVLFDLDEDDEDTKPVPNRLTKGGQQKNSQKGQHTEGRQTQSRPTQNVPGPRRTIHHA  540

Query  541  SAPLTDNDRRNEPSGSTSPRMLTPINEEADPLDDADDETSSLPPLESDDEEQDRDGTSNR  600
            SAPLTDNDR NEPSGSTSPRMLTPINEEADPLDDADDETSSLPPLESDDEEQDRD TSNR
Sbjct  541  SAPLTDNDRGNEPSGSTSPRMLTPINEEADPLDDADDETSSLPPLESDDEEQDRDETSNR  600

Query  601  TPTVAPPAPVYRDHSEKKELPQDEQQDQDHTQEARNQDSDNTQSEHSFEEMYRHILRSQG  660
            TPTVAPPAPVYRDHSEKKELPQDEQQDQDHTQEARNQDSDNTQ EHSFEEMYRHILRSQG
Sbjct  601  TPTVAPPAPVYRDHSEKKELPQDEQQDQDHTQEARNQDSDNTQPEHSFEEMYRHILRSQG  660

Query  661  PFDAVLYYHMMKDEPVVFSTSDGKEYTYPDSLEEEYPPWLTEKEAMNEENRFVTLDGQQF  720
            PFDAVLYYHMMKDEPVVFSTSDGKEYTYPDSLEEEYPPWLTEKEAMNEENRFVTLDGQQF
Sbjct  661  PFDAVLYYHMMKDEPVVFSTSDGKEYTYPDSLEEEYPPWLTEKEAMNEENRFVTLDGQQF  720

Query  721  YWPVMNHKNKFMAILQHHQ  739
            YWPVMNHKNKFMAILQHHQ
Sbjct  721  YWPVMNHKNKFMAILQHHQ  739



Lambda      K        H        a         alpha
   0.314    0.131    0.378    0.792     4.96 

Gapped
Lambda      K        H        a         alpha    sigma
   0.267   0.0410    0.140     1.90     42.6     43.6 

Effective search space used: 488601


  Database: User specified sequence set (Input: ARG44037).
    Posted date:  Unknown
  Number of letters in database: 739
  Number of sequences in database:  1



Matrix: BLOSUM62
Gap Penalties: Existence: 11, Extension: 1
Neighboring words threshold: 11
Window for multiple hits: 40
```