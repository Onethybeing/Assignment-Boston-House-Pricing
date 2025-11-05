# Boston Housing Price Predictor (Neural Net)

This project is a simple neural network I built to guess Boston housing prices (the 'MEDV' column) using a few features from the `housing.csv` dataset.

It's built just with **NumPy**, no big ML libraries like TensorFlow or PyTorch.

The main notebook (`boston_housing_nn.ipynb`) tests out a few different setups for the network (like 3, 4, or 5 hidden neurons) and uses cross-validation (5-fold and 10-fold) to see how well each one does.


##  What's in here?

* `boston_housing_nn.ipynb`: The main Jupyter Notebook with all the code.
* `housing.csv`: The dataset. **It needs to be in the same folder as the notebook.**
* `requirements.txt`: The Python libraries you need.
* `README.md`: This file.

---

##  How to run this

1.  **Get the files:**
    First, just download all the files (the `.ipynb` notebook, `housing.csv`, and `requirements.txt`) into one folder.

2.  **Set up your environment (optional but a good idea):**
    Open your terminal, `cd` into the project folder, and make a virtual environment:
    ```bash
    python -m venv venv
    ```
    Then, activate it:
    * Mac/Linux: `source venv/bin/activate`
    * Windows: `venv\Scripts\activate`

3.  **Install the stuff:**
    In that same terminal (with the venv active), run this to install the libraries from the `requirements.txt` file:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Start Jupyter:**
    Now, just type:
    ```bash
    jupyter notebook
    ```
    This should open up in your browser.

5.  **Run the notebook:**
    * Click `boston_housing_nn.ipynb` in the browser.
    * In the top menu, just click **Cell > Run All**.
    * It will run all the code blocks from top to bottom. You'll see the output print right there in the notebook, including the final summary.

---

##  Final Results

After it runs, it will print out this summary showing the average error (MSE) for each test. **Lower is better!**

