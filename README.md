# Kin & Bean — Philippine Address Selector + Tally Order Form

This free GitHub Pages page collects a Philippine delivery address, then opens the existing Tally coffee order form embedded on the same page. Selected address values are passed as URL parameters to Tally hidden fields and prefill the existing delivery-address questions.

## Live page
https://kinbeancoffeeco-sudo.github.io/kin-bean-address-selector/

## Address data
- Source: Philippine Statistics Authority (PSA), Philippine Standard Geographic Code (PSGC).
- Pinned source data: `Tenasia/ph-psgc`, release `2026-Q2`, distributed through jsDelivr.
- The selector applies PSA's 3Q 2026 correction from “Lambangan” to “Lambagan” in Cabanglasan, Bukidnon.
- The data covers all 18 regions, 82 provinces, 149 cities, 1,493 municipalities and 42,010 barangays in the pinned release.
- Data reference: https://psa.gov.ph/classification/psgc

## Tally integration
The form `RW4xjj` contains hidden fields named exactly:
`region`, `province`, `city_municipality`, `barangay`, `street_address`, `address_landmark`.

The selector passes these values to the embedded Tally form. The existing address input fields use the hidden fields as their default answers, so the customer can review or edit the values before submitting. The Review & Submit page displays the selected address components.

## Important
Use the GitHub Pages URL above as the public order-form link on Carrd and other channels. The direct Tally URL can still be opened, but customers who bypass this page will not have the address selector prefill.

GitHub Pages is free. The address lists are loaded from a pinned public JSON data release; internet access is required to load the directory.
