# Domain sources

The bar for a domain claim (a defect taxonomy, a threshold or a process rule) is at least three independent references, two of
them dedicated to the claim, with their assumptions checked against this project.

## Names of wafer map patterns

Four claims are registered. Each says only that cited works use a name for an arrangement on a wafer map; none states a cause.
Which of the dataset's classes shows that arrangement is my own judgement of images, not a claim of any source.

| name | what cited works use it for | sources | limit |
|---|---|---|---|
| Scratch | an elongated, line-like arrangement | [1] [2] [3] | no source gives a criterion for broken or faint lines |
| Center | a group at the wafer centre | [2] [3] [4] | the third support is weak: a class label of one site |
| Donut | a donut-shaped group | [2] [3] [4] | not every work means a ring with a hole; the third support is weak |
| Random | failures or defects scattered without a distinct shape | [1] [2] [3] | the works mean different things by it |

1. K. W. Tobin, S. S. Gleason, T. P. Karnowski, S. L. Cohen, F. Lakhani, *Automatic Classification of Spatial Signatures on
   Semiconductor Wafermaps*, 1997. [osti.gov](https://www.osti.gov/servlets/purl/453520)
2. A. A. Ezzat, S. Liu, D. S. Hochbaum, Y. Ding, *A Graph-Theoretic Approach for Spatial Filtering and Its Impact on Mixed-Type
   Spatial Pattern Recognition in Wafer Bin Maps*, IEEE Trans. Semiconductor Manufacturing 34(2), 2021.
   [doi.org](https://doi.org/10.1109/TSM.2021.3062943)
3. Y. Byun, J.-G. Baek, *Mixed Pattern Recognition Methodology on Wafer Maps with Pre-trained Convolutional Neural Networks*,
   ICAART 2020. [doi.org](https://doi.org/10.5220/0009177909740979)
4. T. P. Karnowski, K. W. Tobin, S. S. Gleason, F. Lakhani, *The Application of Spatial Signature Analysis to Electrical Test
   Data: Validation Study*. [osti.gov](https://www.osti.gov/servlets/purl/3922)

No threshold or process rule is registered. The numbers the report uses to divide a wafer map into zones are my own declared
values, without a source.

## Data model shapes

The repositories below were read only to compare the shape of data models. No number or correctness claim is drawn from them, and
nothing of theirs is copied here.

| repository | looked at for |
|---|---|
| [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) | process routes, recipe parameters, material lots |
| [factorysemantics/factorysemantics-mes](https://github.com/factorysemantics/factorysemantics-mes) | routing steps, unit genealogy |
| [Jonastjep/NEMS_Fabrication](https://github.com/Jonastjep/NEMS_Fabrication) | how a wet-etch recipe is written down |
| [aws-samples/sample-cv-image-verification](https://github.com/aws-samples/sample-cv-image-verification) | representing an assessment that could not be made |
| [manankapoor23/typed-decision](https://github.com/manankapoor23/typed-decision) | representing a typed decision |
