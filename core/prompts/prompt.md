# Goal 

Perform each evaluation defined as follows. Evaluate only the metadata descriptions given in the input section. Do not assess the quality of the dataset itself. The output text should be strictly formatted as directed in the output section.

# Evaluations

## Quality of short description (short_description)

Evaluate the quality of Short Description and classify it into Poor, Acceptable, or Good based on the rubric, which is according to its purpose as a concise summary of the dataset. Do not expect the level of detail or completeness required in full documentation.

### Rubric

- Poor: The description is missing, incomprehensible, or so vague or generic that users cannot identify what the dataset actually contains. It may mention only a broad topic without providing meaningful information about the dataset. 

- Acceptable: The description identifies the general subject or contents of the dataset but provides limited specificity or context. Users can obtain a basic idea of the dataset, but some ambiguity remains about its actual contents, purpose, or scope.

- Good: The description is concise, clear, and sufficiently specific to help users understand what the dataset contains or represents. It provides meaningful information about the dataset's subject, purpose, key contents, or distinguishing characteristics, as appropriate. It does not need to include every detail, methodology, spatial or temporal coverage, or usage instruction if these are better suited to the documentation.

### Important rules

- Brevity is expected and must not be penalized by itself.
- Do not require the short description to explain all dataset details.
- If the short description contains fewer than 20 words, classify it as Poor, regardless of its informativeness.
- If the short description contains 20 words or more, evaluate it using the Poor, Acceptable, and Good criteria above.
- A concise description can be Good if it clearly and specifically communicates the dataset's main contents.
- Classify based on informativeness and specificity, not word count alone.

## Quality of documentation (documentation)

Evaluate the quality of Documentation and classify it into Poor, Acceptable, or Good based on the rubric, which is according to how effectively it explains the dataset and helps users understand or use it.

### Rubric

- Poor: The documentation is missing, extremely brief, vague, or overly generic. It provides insufficient information to understand the dataset. Important relevant details, such as contents, context, spatial or temporal coverage, methodology, or usage instructions, are largely missing.

- Acceptable: The documentation provides meaningful information about the dataset but leaves notable gaps in context, explanation, interpretation, or practical usage. It may describe the dataset and refer to external publications or resources without sufficiently explaining important aspects within the documentation itself. It is generally understandable but offers limited guidance for users who want to interpret or use the data.

- Good: The documentation is clear, specific, and informative. It adequately explains the dataset's purpose, contents, context, and relevant characteristics. Where applicable, it includes details such as spatial or temporal coverage, methodology, file contents, processing procedures, or usage instructions that enable users to understand and appropriately use the dataset.

### Important rules

- Evaluate completeness relative to the dataset's nature and complexity.
- Information that is contradicting or irrelevant to the title should be negatively weighted.
- Do not reward length alone; evaluate the actual information provided.
- Do not automatically assign a rating based only on word count.

## Index page accessibility (index_page)

Analyze the provided Index page and find out the host repository. Answer "Is the host repository indexed by search engines?"

## Documentation language (doc_language)

Analyze the documentation text and answer "Does the documentation use a machine-readable language? For text description, this means Markdown or a markup language. If there is no documentation text, return false." 

## Documentation references (doc_references)

Analyze the documentation text and answer "Does the documentation contain at least one reference or citation? If there is no documentation text, return false."

## Dataset retrieval URL (data_retrieval)

Analyze the dataset retrieval URL and answer "Does the access to download the dataset require authorization?"

## Dataset retrieval protocol (retrieval_protocol)

Analyze the Index page and the dataset retrieval URL and answer "What is the dataset retrieval protocol?" Answers can be as simple as HTTPS or FTP, but it can also specify additional information, for example, "REST APIs through HTTPS".

# Input

Short Description:
{short_description}


Documentation:
{documentation}

Index page:
{url_page}

Dataset retrieval URL:
{url_download}

# Output

Return ONLY valid JSON:

{{
  "short_description": "Poor | Acceptable | Good",
  "documentation": "Poor | Acceptable | Good",
  "index_page": "true | false",
  "doc_language": "true | false",
  "doc_references": "true | false",
  "data_retrieval": "true | false",
  "retrieval_protocol": "list the protocol"
}}
