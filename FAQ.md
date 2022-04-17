### 1. Can RagTag work with multiple haplotypes or polyploids?
Consistent with convention, RagTag expects that genome assemblies only represent one homologous genome at a time (though they may represent many homoeologous genomes). Please read Heng Li’s blog post to learn about how genome assemblies are used to represent samples with more than one haplotype. 

- [initial blog](https://lh3.github.io/2021/04/17/concepts-in-phased-assemblies)
- [introducing “dual” assemblies](http://lh3.github.io/2021/10/10/introducing-dual-assembly)

I have one addendum to these posts, which is that despite the use of the term “dual”, the principle of dual assemblies should, in theory, be applicable to samples with more than two haplotypes (e.g. autopolyploids). Also, we can consider assemblies representing monoploid genomes or genomes with negligible heterozygosity (inbreds, double haploids etc.) as “haplotype-resolved”.

Using terminology from these blog posts, we can say that, in keeping with convention, RagTag expects input genome assemblies to be one of the following:

- A “squashed” / "collapsed" / "consensus" assembly
- A “primary” assembly
- One assembly from a set of “dual” assemblies
- One assembly from a set of “haplotype-resolved” assemblies

So yes, RagTag can work with multiple haplotypes and polyploids. One may just need to run RagTag multiple times on separate assemblies, where applicable. 


**What about false duplications?**  
A common type of misassembly is false duplication of alleles. Though genome assemblies should represent just one homologous allele at each locus, sometimes multiple alleles from the same locus are incorrectly placed next to each other in a genome assembly [1]. Of all the RagTag tools and utilities, only `correct` attempts to correct misassemblies, and even so, `correct` cannot correct false duplications. Therefore, such misassemblies should be corrected prior to using RagTag. Some genome assemblers, such as Hifiasm, will correct these errors automatically. Or, one can use tools such as [purge_dups](https://github.com/dfguan/purge_dups) to remove such errors. 


<sub>1. Rhie, A., McCarthy, S.A., Fedrigo, O. et al. Towards complete and error-free genome assemblies of all vertebrate species. Nature 592, 737–746 (2021). </sub>
