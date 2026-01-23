## Note

**Fitbit sync may have limitations.**  
If you encounter any issues, please open a GitHub issue and share the JSON file from the `mock_data` directory of the `SparkyFitnessServer` container so I can troubleshoot effectively. You can DM me in discord to avoid sharing publicly in Github.

Since I don’t own a Fitbit device, this integration was tested using sample data only. Your anonymized JSON data will help me fine-tune and improve the integration.  
⚠️ **Make sure to remove or mask all personal information before sharing.**

---

## Fitbit Setup Instructions

1. Go to the Fitbit Developer Portal  
   https://dev.fitbit.com/apps

2. Create a new app using the following details as a reference:

   <img width="877" height="1188" alt="Fitbit app setup example" src="https://github.com/user-attachments/assets/5aea551e-2edf-4982-a642-bc5820b11eaa" />

3. Update the **Client ID** and **Client Secret** in the SparkyFitness External Data Provider for Fitbit.

4. Connect to Fitbit from SparkyFitness.

5. Grant permission to allow SparkyFitness to sync data from Fitbit.

   <img width="615" height="591" alt="Fitbit permission screen" src="https://github.com/user-attachments/assets/08b23c66-f6b2-404e-b6cb-eb84d8432aff" />

6. Once the provider is activated, you should be able to sync data from Fitbit successfully.

   <img width="1316" height="152" alt="Fitbit sync success" src="https://github.com/user-attachments/assets/7b1d5b13-c864-4ab4-b6d4-539045f7cbad" />
