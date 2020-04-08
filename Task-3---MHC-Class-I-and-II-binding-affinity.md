Unfortunately, only a few state of the art MHC class I and II binding prediction tools are available. The most commonly used tool is NetMHCPan I / II, which is unfortunately not open source and more or less proprietary. However, in the recent 2-3 years a few tools were released, which are open source, Python based, have Conda packages, have the same prediction performance as NetMHCPan and are actually way faster.

Our candidates are:
1. [MHCFlurry](https://github.com/openvax/mhcflurry) for class I prediction
## [The starter code for MHC Class 1 prediction using MHCFlurry library](https://colab.research.google.com/drive/1BVqyFaDH3k0ZDH1YkYJL2dKu8VkmbGWd)
2. [MHCNuggets](https://github.com/KarchinLab/mhcnuggets) for class I **and** class II

However, since both tools aren't that easily integrated into other workflows, they were integrated into [Fred2](https://github.com/FRED-2/Fred2) and are part of the EpitopePrediction classes. Big drawback: Fred2 requires python2, since it's not really maintained anymore. Hence, if we want to stick to Python 3 and we should, then we have to reimplement the interfacing ourselves. Not difficult, but wastes a little bit of time.

Reference papers:
1. [NetMHCPan4.0](https://www.ncbi.nlm.nih.gov/pubmed/28978689) 
2. [MHCFlurry](https://www.sciencedirect.com/science/article/pii/S2405471218302321)
3. [MHCNuggets](https://cancerimmunolres.aacrjournals.org/content/early/2019/12/21/2326-6066.CIR-19-0464)