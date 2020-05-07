We will build out the FAQ over time to capture the most relevant information for you to leverage.  

<details>
<summary>What versions of Purity are supported for FlashArray?</summary> 
* Purity 5.2.4 or higher supports ZTP
</details>

<details>
<summary>What versions of Purity are supported for FlashBlade?</summary> 
* Purity 1.8.1 or higher supports ZTP
</details>

<details>
<summary>Why can't I query the FlashArray using the ZTP Tool?</summary>

* Verify that the Array is running Purity **5.2.4** or higher.

* Make sure you are using the DHCP IP for **CT1.ETH0** (not CT0.ETH0).  The ZTP REST API is only listening on CT1.ETH0.

* Make sure you have network connectivity from your client (where you are running the ZTP tool) to the Array on port **8081**.  This is the port the ZTP REST API is listening on while in ZTP mode.

* The ZTP tool only connects to a FlashArray that is in "ZTP Mode".  ZTP Mode enables an API endpoint that is only available for the ZTP initialization.  If the array has already been initialized, or is not in a factor reset state, the ZTP tool will not work since this API endpoint is disabled on the Array.  (see FAQ titled "How to reset a FlashArray to enable ZTP Mode?".
</details>

<details>
<summary>How to reset a FlashArray to enable ZTP Mode?</summary> 

* coming soon...
</details>

<details>
<summary>Why do I get an warning popup from MS Windows when I launch the ZTP Tool?</summary> 

* At this time, we haven't signed the compiled executable with a signing certificate.  If you don't feel comfortable running the unsigned executable, you can compile it yourself since we provide the source code in the repo.

</details>