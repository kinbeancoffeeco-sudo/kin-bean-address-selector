# Kin & Bean — Philippine Address Selector

A cascading address selector for the Kin & Bean order form.

## Publish with GitHub Pages

1. Open this repository's **Settings** tab.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**, then click **Save**.
5. Wait for deployment to complete. GitHub will display the published URL in this Pages section.

## Data and integration

The page currently loads PSGC geographic data from a pinned third-party dataset endpoint. It sends a `KINBEAN_ADDRESS_UPDATE` message to its parent page. Embedding the page in Tally does not, by itself, populate Tally answer fields; a field bridge and end-to-end test are still required before live use.

Please credit the Philippine Statistics Authority (PSA) as the source of PSGC codes and names.
