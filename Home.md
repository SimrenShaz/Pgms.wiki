p4 - import pandas as pd

def explore_dataset(file_path):
    # Check if the file is a CSV or Excel file
    if file_path.endswith('.csv'):
        # Load CSV file into a pandas DataFrame
        df = pd.read_csv(file_path)
    elif file_path.endswith('.xlsx'):
        # Load Excel file into a pandas DataFrame
        df = pd.read_excel(file_path)
    else:
        print("Unsupported file format. Please provide a CSV or Excel file.")
        return
    
    # Display basic information about the DataFrame
    print("Dataset information:")
    print(df.info())
    
    # Display the first few rows of the DataFrame
    print("\nFirst few rows of the dataset:")
    print(df.head())
    
    # Display summary statistics for numerical columns
    print("\nSummary statistics:")
    print(df.describe())
    
    # Display unique values for categorical columns
    print("\nUnique values for categorical columns:")
    for column in df.select_dtypes(include='object').columns:
        print(f"{column}: {df[column].unique()}")

# Example usage
file_path = 'C:\\Users\\Simren Shaz\\OneDrive\\Desktop\\p4.csv'  # Change this to the path of your CSV or Excel file
explore_dataset(file_path)

[03/07/24, 7:19:51 AM] Simmy: import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

def visualize_dataset(file_path):
    # Load the dataset into a pandas DataFrame
    df = pd.read_csv(file_path)
    
    # Plot scatter plots
    sns.pairplot(df)
    plt.title("Pairplot of the Dataset")
    plt.show()
    
    # Plot bar chart for categorical column (assuming the first column is categorical)
    if df.iloc[:, 0].dtype == 'object':
        sns.countplot(x=df.columns[0], data=df)
        plt.title("Bar Chart of Categorical Column")
        plt.xlabel(df.columns[0])
        plt.ylabel("Count")
        plt.show()
    else:
        print("No categorical column found to plot bar chart.")

# Example usage
file_path = 'C:\\Users\\Simren Shaz\\OneDrive\\Desktop\\p4.csv'  # Change this to the path of your CSV file
visualize_dataset(file_path)

[03/07/24, 7:25:44 AM] Simmy: import pandas as pd
from sklearn.datasets import load_iris
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler

# Load Iris dataset
iris = load_iris()
iris_df = pd.DataFrame(data=iris.data, columns=iris.feature_names)
iris_df['target'] = iris.target

def preprocess_dataset(df):
    # Simulate missing values in the first column
    df.iloc[::10, 0] = float('NaN')
    
    # Handle missing data
    imputer = SimpleImputer(strategy='mean')
    df[df.columns] = imputer.fit_transform(df[df.columns])
    
    # Perform feature scaling
    scaler = StandardScaler()
    df[df.columns[:-1]] = scaler.fit_transform(df[df.columns[:-1]])
    
    return df

# Preprocess Iris dataset
preprocessed_df = preprocess_dataset(iris_df)

print("Preprocessed dataset:")
print(preprocessed_df.head())

[03/07/24, 7:48:23 AM] Simmy: 8. import numpy as np
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Load iris dataset
iris = load_iris()
X = iris.data
y = iris.target

# Convert the data to a pandas DataFrame for easier manipulation
iris_df = pd.DataFrame(data=X, columns=iris.feature_names)
iris_df['target'] = y

# Split the dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Initialize Linear Regression model
linear_regression = LinearRegression()

# Train the model
linear_regression.fit(X_train, y_train)

# Make predictions on the testing set
y_pred = linear_regression.predict(X_test)

# Evaluate the model's performance
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print("Mean Squared Error:", mse)
print("R-squared Score:", r2)

[03/07/24, 7:49:46 AM] Simmy: 9. import numpy as np
import pandas as pd

from sklearn.datasets import load_iris

from sklearn.model_selection import train_test_split

from sklearn.tree import DecisionTreeClassifier, plot_tree

import matplotlib.pyplot as plt

# Load Iris dataset
iris = load_iris()
X = iris.data
y = iris.target

# Split the dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Initialize Decision Tree classifier
decision_tree = DecisionTreeClassifier()

# Train the classifier
decision_tree.fit(X_train, y_train)

# Visualize the decision tree
plt.figure(figsize=(12, 8))
plot_tree(decision_tree, feature_names=iris.feature_names, class_names=iris.target_names, filled=True)
plt.show()

[03/07/24, 7:51:10 AM] Simmy: 10. import numpy as np
import matplotlib.pyplot as plt

from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans

# Generate sample data
X, y = make_blobs(n_samples=500, centers=4, cluster_std=0.8, random_state=42)

# Create a K-Means Clusterer with 4 clusters
kmeans = KMeans(n_clusters=4, random_state=42)

# Fit the data
kmeans.fit(X)

# Get cluster labels
labels = kmeans.labels_

# Plot the data with cluster labels
plt.figure(figsize=(8, 6))

plt.scatter(X[:, 0], X[:, 1], c=labels, cmap='viridis')
plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1], s=100, c='red', label="Centroids")

plt.title('K-Means Clustering')
plt.xlabel('X')
plt.ylabel('Y')
plt.legend()

plt.show()

