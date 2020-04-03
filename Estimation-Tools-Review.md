The purpose of this page is to review available Python estimation tools in order to select one for prototyping estimation integration.  The activitysim sub-models to be integrated and estimated at this point in time are auto ownership, work location, and tour mode choice.  Auto ownership is a multinomial logit model with a few alternatives, work location is a multinomial logit (MNL) model with size terms and many alternatives, and tour mode choice is a nested logit (NL) with a few alternatives and a significant amount of data.  

| **Feature**   | **Description** | **[larch](https://github.com/jpn--/larch)**| **[PandasBiogeme](https://github.com/michelbierlaire/biogeme)**  | **[pylogit](https://github.com/timothyb0912/pylogit)** | **[choicemodels](https://github.com/UDST/choicemodels)** | 
|---------------|-----------------|-------------|-------------------|------------------|------------------|
| Includes MNL | x | x | x |x |x |
| Includes NL  | x | x | x |x |x |
| Large alternative sets | x | x | x |x |x |
| Active development | x | x | x |x |x |
| Sufficient user community | x | x | x |x |x |
| Sufficient documentation | x | x | x |x |x |
| Industry maintainer | x | x | x |x |x |
| Easy-to-use, not too "researchy" | x | x | x |x |x |

We've decided to use larch for prototyping because it supports MNL and NL, large alternative sets, is designed for linear models and is therefore straightforward to use, is active, is maintained by a member of the industry, has good documentation, and has a sufficient user base.