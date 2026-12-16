<script lang="ts">
  import { ALL_SPDX_IDS } from "../lib/spdx";
  import { normalizeFormArrays } from "../lib/utils/tagNormalization";
  import { renderYaml, validateForm } from "../lib/utils/yamlRender.svelte";
  import {
    COMMON_LICENSES,
    languageTags,
    type SoftwareSchema,
  } from "../schemas";
  import Bubble from "./Bubble.svelte";
  import Card from "./Card.svelte";
  import Field from "./Field.svelte";
  import MultiSelector from "./MultiSelector.svelte";

  let formData = $state({
    name: "",
    description: "",
    licenses: [],
    link: undefined,
    tags: [],
    docs: undefined,
    languages: [],
    project: undefined,
    repository: "",
  } as SoftwareSchema);
  // Form validation using $derived
  let validation = $derived(validateForm(formData));
  let isFormValid = $derived(validation.isValid);
  let yamlContent = $state(""); // Declare yamlContent variable
  let cardContent = $state({});
  let tags = $state("");
  const LICENSE_REF_PREFIX = "LicenseRef-";
  const spdxCanonicalMap = new Map<string, string>(
    ALL_SPDX_IDS.map((license) => [license.toLowerCase(), license]),
  );
  const languageCanonicalMap = new Map<string, string>(
    languageTags.map((language) => [language.toLowerCase(), language]),
  );

  function normalizeLicenseInput(input: string): string {
    const value = input.trim();
    if (!value) {
      return "";
    }

    if (value.startsWith(LICENSE_REF_PREFIX)) {
      const customName = value.slice(LICENSE_REF_PREFIX.length).trim();
      return customName ? `${LICENSE_REF_PREFIX}${customName}` : "";
    }

    const canonicalSpdx = spdxCanonicalMap.get(value.toLowerCase());
    if (canonicalSpdx) {
      return canonicalSpdx;
    }

    return `${LICENSE_REF_PREFIX}${value}`;
  }

  $effect(() => {
    formData.tags = tags
      .split(",")
      .map((tag) => tag.trim())
      .filter((tag) => tag !== "");
  });

  $effect(() => {
    // Only generate YAML if the form is valid
    let output = "";
    const normalizedFormData = normalizeFormArrays(
      formData,
      languageCanonicalMap,
    );
    if (isFormValid) {
      console.log("Valid");
      output = renderYaml(normalizedFormData);
    }
    yamlContent = output;
    cardContent = { ...normalizedFormData };
  });

  function copyYamlToClipboard() {
    navigator.clipboard.writeText(yamlContent);
  }
</script>

<div class="container mx-auto px-2 sm:px-4">
  <div class="mb-6">
    <h2 class="text-2xl font-semibold mb-2 font-omsf-title">Add New Entry</h2>
    <p class="text-gray-600 font-omsf-descriptive md:max-w-1/2">
      This form shows how your project will look when added to the directory.
      Once completed, click "Copy YAML" and open a PR <a
        href="http://github.com/omsf/omsf-directory"
        class="underline"
        target="_blank"
        rel="noopener noreferrer"
      >
        here
      </a>. Create a YAML file with your copied contents in the software,
      workflows, or infrastructure folder. We will review your submission as
      soon as we can!
    </p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
    <!-- Form section (left column on medium+ screens) -->
    <div>
      <Field
        bind:value={formData.name}
        type="text"
        name="Name"
        required
        placeholder="Software Name"
        description="Enter the name of the software"
        error={validation.fieldErrors.name?.[0]}
      ></Field>
      <Field
        bind:value={formData.description}
        type="text"
        name="Description"
        required
        placeholder="Short Description"
        description="A simple description"
        error={validation.fieldErrors.description?.[0]}
      ></Field>
      <Field
        bind:value={formData.repository}
        type="url"
        name="Repository URL"
        required
        placeholder="https://..."
        description="The project's main repository"
        error={validation.fieldErrors.repository?.[0]}
      ></Field>
      <Field
        bind:value={formData.link}
        type="url"
        name="Project URL"
        required={false}
        placeholder="https://..."
        description="The project's main url"
        error={validation.fieldErrors.link?.[0]}
      ></Field>
      <Field
        bind:value={formData.docs}
        type="url"
        name="Project Docs"
        required={false}
        placeholder="https://..."
        description="The project's main documentation"
        error={validation.fieldErrors.docs?.[0]}
      ></Field>
      <MultiSelector
        bind:value={formData.licenses}
        name="Licenses"
        list={Array.from(COMMON_LICENSES)}
        description="Enter SPDX IDs; non-SPDX values are converted to LicenseRef-"
        required={true}
        placeholder="Enter SPDX or custom license"
        addButtonText="Add"
        predefinedSectionTitle="Select from predefined licenses:"
        customSectionTitle="Add custom license:"
        allowCustom={true}
        normalizeCustomItem={normalizeLicenseInput}
        error={validation.fieldErrors.licenses?.[0]}
      ></MultiSelector>
      <p class="-mt-4 mb-6 text-sm text-gray-500 font-omsf-descriptive">
        <span class="block">
          Example: <code>Proprietary</code> becomes
          <code>LicenseRef-Proprietary</code>
        </span>
        <span class="block">
          LicenseRef format details:
          <a
            href="https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions/"
            class="underline"
            target="_blank"
            rel="noopener noreferrer"
          >
            SPDX license expressions spec
          </a>
        </span>
      </p>
      <Field
        bind:value={tags}
        type="text"
        name="Tags *"
        required={false}
        placeholder="Cheminformatics, Molecular Modeling, 3D Geometry"
        description="Comma-separated tags, each starting with an uppercase letter or digit"
        error={validation.fieldErrors.tags?.[0]}
      ></Field>
      <MultiSelector
        bind:value={formData.languages}
        name="Languages"
        list={languageTags}
        description="Select from predefined programming languages or add custom languages for your project."
        required={true}
        placeholder="Enter custom language..."
        addButtonText="Add"
        predefinedSectionTitle="Select from predefined languages:"
        customSectionTitle="Add custom language:"
        allowCustom={true}
        error={validation.fieldErrors.languages?.[0]}
      ></MultiSelector>
    </div>

    <!-- YAML preview section (right column on medium+ screens) -->
    <div class="grid grid-cols-1 justify-items-center">
      <div>
        <div class="mb-4">
          <Card {...cardContent}></Card>
        </div>
        <Bubble onclick={() => copyYamlToClipboard()} disabled={!isFormValid}>
          Copy YAML
        </Bubble>
      </div>
    </div>
  </div>
</div>
