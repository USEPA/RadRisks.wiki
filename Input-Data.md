The files for the input data can be found where RadRisks is installed on your computer in the [resources folder](https://github.com/davborre/RadRisks/tree/main/src-tauri/resources). They are in an [encoded binary format](https://github.com/bincode-org/bincode) and can be viewed nicely in tables within RadRisks itself.

# Risk Coefficient Data Organization
Starting from the resources folder, the binary files are organized by intake method, radionuclide, absorption type, and finally cancer.
For example, the encoded inhalation esophagus risk coefficients for Ac-224 fast absorption can be found at [resources/inhalation/ac224/f/esophagus.bin](https://github.com/davborre/RadRisks/blob/main/src-tauri/resources/inhalation/ac224/f/esophagus.bin).
 
# Updating Risk Coefficient Data
This general flow can be used to update the risk coefficient data used by RadRisks:
1. Convert the risk coefficients for the chosen intake method, radionuclide, absorption type, and cancer to JSON format.
2. Use serde_json (I used [from_str](https://docs.rs/serde_json/latest/serde_json/fn.from_str.html)) to convert the json to a Rust HashMap<String, [f32;6]>.
3. Use bincode's [serialize_into](https://docs.rs/bincode/latest/bincode/fn.serialize_into.html) to write the new risk coefficients to a file using the same conventions as stated above, replacing the previous file if there is one.