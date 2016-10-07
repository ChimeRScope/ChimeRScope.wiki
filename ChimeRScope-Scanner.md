`<tool id="ChimeRScope_Scanner" name="ChimeRScope_Scanner" version="1.0">
    <requirements>
        <requirement type="package" version="1.0">ChimeRScope</requirement>
        <yield/>
    </requirements>

    <description>Identifies Fusion Event Supporting Reads FESR among discordant reads</description>
    <command>
        #set kmer_lib_path = ''
        #if $klibSource.selectklibSource == "buildin":
            #set kmer_lib_path = $klibSource.prebuild.fields.path
        #else:
            #set kmer_lib_path = $klibSource.ownFile
        #end if
        
        java -Xmx20g -jar ~/shed_tools/myTools/chimeRScope/ChimeRScope.jar Scanner
            -galaxy
            -fq1 "${input1}" 
            -fq2 "${input2}"
            -k ${k_value}
            -d ${d_value}
            -lib ${kmer_lib_path}
            -t 10
            -o chimeRScope_out
        
    </command>
    <inputs>
        <param format="fastqsanger" name="input1" type="data" label="RNA-Seq FASTQ file, sorted by read name" help="Nucleotide-space: Must have Sanger-scaled quality values with ASCII offset 33"/>
        <param format="fastqsanger" name="input2" type="data" label="RNA-Seq FASTQ file, sorted by read name" help="Nucleotide-space: Must have Sanger-scaled quality values with ASCII offset 33"/>
        <expand macro="klibSourceConditional">
          <options from_data_table="kmer_lib">
            <filter type="sort_by" column="2"/>
            <validator type="no_options" message="No k-mer libraries are available for the selected input dataset"/>
          </options>
        </expand>
        <param name="k_value" type="integer" value="17" label="The value of k used" help="Must match the k value of the chosen k-mer library" />
        <param name="d_value" type="integer" value="12" label="The distance of allowed overlap, suggested value is d=k-5" help="Please refer to ChimeRScope paper or our website for details of how to choose this value" />
    </inputs>
    <outputs>
        <data name="output1" format="crs_fesr" from_work_dir="chimeRScope_out/raw_FESRs.txt"/>
    </outputs>

    <macros>
      <import>chimeRScope_macros.xml</import>
    </macros>

    <tests>
        <test>
            <param name="input1" value="1.bam" ftype="bam" />
            <output name="output1" file="1_sort.bam" ftype="bam" sort="True"/>
        </test>
    </tests>
    <help>

    </help>
</tool>
`