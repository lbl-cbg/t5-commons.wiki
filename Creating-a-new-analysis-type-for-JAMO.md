In JAMO, the term _analysis_ is used to describe a collection of files. It stems from the idea that a data analysis pipeline produces a collection of files that should be stored together. However, there is nothing that precludes storing any collection of files together, regardless of their provenance.

# Create a template
The first thing you will need to do is write a template that schematizes the metadata for the collection, the files that will be a part of the collection, and the metadata for each file in the collection. You can see an example template [here](https://github.com/lbl-cbg/t5-commons/blob/5a0584d513d9237663e7c1571a2e034fd85e1a16/data_management/config/templates/alphafold_results.yaml).

Once you have written your template, submit a pull request to this repository with your template in the `data_management/config/templates` directory. Someone will review your template and help you fix any issues. Once your template is merged in, someone will upload it to the configuration directory for JAMO to use.

# Submitting results
The JAMO API provides an [endpoint](https://data-dev.taskforce5.lbl.gov/doc/JAT/api_reference/analysis/analysis/post) for uploading data. We have tried to simplify this process with some classes is in the [t5common](https://github.com/lbl-cbg/t5-commons/tree/5a0584d513d9237663e7c1571a2e034fd85e1a16/common) package. You will need to extend the [`JATSubmitter`](https://github.com/lbl-cbg/t5-commons/blob/5a0584d513d9237663e7c1571a2e034fd85e1a16/common/t5common/jamo/jat.py#L7) abstract base class. The point of this class is to aggregate metadata and files from a directory containing your collection of files. Once you define the `get_template_data` method and `template_name` property in your `JATSubmitter` subclass, this `JATSubmitter.submit` will handle generating the payload and posting it to the correct endpoint. [Here](https://github.com/lbl-cbg/t5-commons/blob/5a0584d513d9237663e7c1571a2e034fd85e1a16/alphafold/t5af/publish_results.py) is an example of a script that extends `JATSubmitter` and uses it to submit results to JAMO.

## Running your submitter
You will need an API token to submit to JAMO. This token should be made available to your submission script in the `JAMO_TOKEN` environment variable. This is actually a feature of the [`JAMOConnector`](https://github.com/lbl-cbg/t5-commons/blob/5a0584d513d9237663e7c1571a2e034fd85e1a16/common/t5common/jamo/connector.py#L6) class. 

Contact your administrator for obtaining an API key. 


