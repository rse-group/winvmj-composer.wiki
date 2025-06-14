# How to Use WinVMJ Composer To Generate Product
This section will show how to use the WinVMJ Composer to generate product from a product line. To begin, you must first do product configuration to choose the features that you want to be included in your product. WinVMJ Composer supports two types of configuration:
1. Single-Level Configuration
- Used for standard product generation when there are no special requirements. You simply select the desired features in a single step.
2. Multi-Level Configuration
- Multi-Level Configuration is used for a specific need in product generation where step-by-step feature selection is required in the process of product configuration. To get to know about the multi-level configuration need, it will be explained in the Multi-Level Configuration example below.

> ⚠️ Before you begin: Make sure you meet all the prerequisites for using WinVMJ Composer. Please refer to the Preparation page for details.

## Single-Level Configuration
To demonstrate how to use the WinVMJ Composer for Single-Level Configuration, we will use the Bank Account case study as an example of a product line from which a product will be generated.

The Bank Account case study is used to simulate simple transactions in banking systems, such as deposit and withdraw money. You can get this case study and use it by cloning [this](https://gitlab.com/RSE-Lab-Fasilkom-UI/PricesIDE/bank-account-case-study/winvmj-account/-/tree/williams/paper?ref_type=heads) repository and accessing the williams/paper branch. 

It has a Feature Model that looks like in the image given below.
![image](https://github.com/user-attachments/assets/73735e39-3a25-4732-b937-696d72bf4ea7)

1. Create a new configuration file by right-clicking the configs folder, click New, and choose Other
![image](https://github.com/user-attachments/assets/c38881e9-012d-4a0e-9a0f-99691ed6a3f2)

2. Click on the FeatureIDE's Configuration File and click Next
![image](https://github.com/user-attachments/assets/1cfd40f9-1565-4656-bad5-e6d79ba1a0b2)

3. You can leave the Project and Format field as it is but you will need to fill the File name field that will represent the product name. Fill the File Name with your desired product name. For this example, the product name will be "HeroBank". After filling the field, click Finish.
![image](https://github.com/user-attachments/assets/7fb14a0b-8a26-49f8-b482-b47fc50192ef)

4. You can see in the configs folder that a new file is created with the name of the file is the same as the File name field that you input. It contains all the available features in the product line that you can choose to be included in your product. 
> Notice that all the available features are exactly the same as the feature model defined before!

![image](https://github.com/user-attachments/assets/e4f4bc5d-bae6-482d-b86c-5f27391329e1)

5. Now, you need to choose features that you want to be included in your product. For this case study, you are free to choose the features you want without anything to concern. But, feature model can contain constrains that needs to be considered in choosing the features. To choose the features that you want, check the check-box of the feature that you want to include.  For this example, the features that are chosen are: "Overdraft", "DailyLimit", and "InterestEstimation".

![image](https://github.com/user-attachments/assets/dc47dd40-60f3-4a63-bdd4-58967d8e4095)

6. Save the configuration file by pressing the Ctrl + S button or you can simply click on File and click Save.

![image](https://github.com/user-attachments/assets/dafed194-79f4-4a6f-bbfd-cd730bf681f3)

7. After preparing the configuration file, the next step is to generate the product based on the configuration file. The first thing to do is to select the configuration that is made before as the current configuration file in the FeatureIDE. Right click on the configuration file, click on FeatureIDE, and click on "Set as Current Configuration"

![image](https://github.com/user-attachments/assets/a1b8df2e-6288-439a-a0b9-4285e20d7018)

8. If you see on your file explorer, if doesn't exist before, a new folder called src will automatically be generated. If you check the folder content, it will contain all the modules that are selected before in the configuration file.

![image](https://github.com/user-attachments/assets/a7fc428f-c66b-4470-87b6-22f2295414b3)

9. The next step, also the final step for generating a new product, is to compile the generated src folder. Right click on the src folder and click on FeatureIDE > WinVMJ > Compile. Then, wait until the compile process is done.

![image](https://github.com/user-attachments/assets/7a357af4-c345-4df3-bdd2-a77017e66a2f)

10. A new folder called src-gen will automatically be generated that contains the compiled product based on the modules in the src folder. This is the final step in using WinVMJ Composer to generate a new product.

![image](https://github.com/user-attachments/assets/bd82c117-dd70-45d6-b901-96c9b0188bdb)

![image](https://github.com/user-attachments/assets/255c6b0d-2a91-4b93-a5d2-aedae1e0904a)

## Multi-Level Configuration
Multi-Level Configuration is used for a special case of product configuration, where step-by-step feature selection is required in the product configuration process. For this case, we will use the Payment Gateway case study where there is a need to choose the vendors first and then based on the chosen vendors, we will choose the features. This is a perfect example that needs the multi-level configuration.

1. Right click on the root project (for Payment Gateway case study, it is the paymentgateway folder) and click FeatureIDE > WinVMJ > Multi Level Configuration

![image](https://github.com/user-attachments/assets/047381c0-93bb-493a-aee6-e7bebe931e1e)

![image](https://github.com/user-attachments/assets/42863fca-a32e-4c73-984b-92f899103202)

2. Fill the Product Name field with your desired product name and then click Next. For this example, the product name will be "HeroPay"

![image](https://github.com/user-attachments/assets/6e3b0e2a-5f90-43c2-bf06-71e5d6004df2)

3. Check the check-box to choose the Vendor you want to have in your product. For this example, the "Midtrans" and "Oy" vendor will be chosen. (Quick Note: If you see above the feature selection section, there is a label that shows whether Local Configuration is valid or not. WinVMJ Composer determines its validity by checking the feature's constrains and if there are no constrains violated, then you are free to proceed to the Next page. But if not, you cannot proceed to the next page!)

![image](https://github.com/user-attachments/assets/75df9997-109b-4642-8127-6ec239944e6e)

4. Now, check the check-box to choose the Features you want to have in your product. This is where the Multi Level Configuration is special. The Features that are available to choose are based on the previously chosen Vendors. It will show all of the available Features, but you can only choose Features that are available from the chosen vendors. You cannot choose the Features with the gray colored text.

![image](https://github.com/user-attachments/assets/b22e3913-a96c-415e-9473-85e646a796d1)

For this example, the "EWallet" and "RetailOrder" features are chosen. After finish choosing the features, click on Finish.

![image](https://github.com/user-attachments/assets/5ae91180-d4c6-44e6-b0d8-5faaa1a8ab3a)

5. A pop up will show up, telling you that the product configuration is finished and a configuration file has been generated. The generated configuration file contains all the vendors and features you chose before so that if you want to generate a new product with the same configuration, you can re-use the configuration file. (Also, notice that in the configs folder, the newly generated configuration file is selected as the current configuration)

![image](https://github.com/user-attachments/assets/0662f533-3a6a-479e-b2de-4b84763aeb91)

![image](https://github.com/user-attachments/assets/b8e30604-d4e1-40d0-b68a-11b7b58c0dca)

6. If you see on your file explorer, if doesn't exist before, a new folder called src will automatically be generated. If you check the folder content, it will contain all the modules that are selected before.

![image](https://github.com/user-attachments/assets/b121f8ed-7514-49c1-9253-a8fc4cee8729)

7. The next step, also the final step for generating a new product, is to compile the generated src folder. Right click on the src folder and click on FeatureIDE > WinVMJ > Compile. Then, wait until the compile process is done.

![image](https://github.com/user-attachments/assets/8a08a769-32a6-46ba-86da-6d9d10a95e8e)

## Next Step
After knowing and being able to generate new product from a product line, the last thing you need to do is to run the product. Check on the next page by [clicking here!](https://github.com/rse-group/winvmj-composer/wiki/How-to-Run-Product)


