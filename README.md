# Custom_image_path

📘 Overview
This simple project demonstrates how to load an image using PyTorch’s torchvision.io module and convert it into a tensor for further image processing or model input.
It’s a practical example for anyone learning about computer vision, data preprocessing, or PyTorch image handling.

🧩 Features
	•	Reads custom images from a specified path using torchvision.io.read_image
	•	Prints image details such as tensor shape and data type
	•	Easy to extend for dataset preprocessing or model input pipelines

⚙️ Installation

Make sure you have Python 3.8 or later. Then install the required libraries:

pip install torch torchvision 

🧠 Usage
	1.	Clone this repository:

  git clone https://github.com/yourusername/custom_image_path.git
cd custom_image_path

2.Place your image in the correct folder (for example: data/pizza_steak_sushi/test/pizza/).

3.	Update the path in the script if needed:
custom_image_path = Path("data/pizza_steak_sushi/test/pizza/your_image.jpg")

4. Run the script:
   python custom_image_path.py

   🧾 Example Output
Custom image tensor:
torch.Size([3, 512, 512])
Custom image shape: torch.Size([3, 512, 512])
Custom image datatype: torch.uint8


💡 Notes

You can modify this example to:
	•	Apply transforms using torchvision.transforms
	•	Visualize images with matplotlib
	•	Use it as a starting point for training a CNN on your dataset

⸻


  
