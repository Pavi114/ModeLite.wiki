## What is ModeLite?
A graphic interface which allows a user to customize and train ML and DL models, without writing a single line of code. Built using Tensorflow.js, training is done within the browser, which reduces the hassle of uploading large datasets. With this project, creating your own models becomes as easy as uploading a CSV dataset, selecting the characteristics of your model, and downloading the trained model.

## Projects
The following are some ideas on which your project can be based upon. Individually they aren't monumental and several of these can be combined to form a singular project. Feel free to explore your own ideas as well. Please take a look at the [code of conduct](https://github.com/Pavi114/ModeLite/CODE_OF_CONDUCT.md) before proceeding with the ideas.

### Frontend UI
Any user interface should be smooth and appealing to look at. Design and implement a UI for customizing, training, and testing models. The current version has plain HTML and CSS. The user interface should be responsive and include a display of the current model architecture as the user customizes it.
### CNN Customization
Integrate support for more customizable arguments for a convolution neural network. The current version supports the customization of input, output, and activation alone. More options related to bias and kernel can be added.

### Data Handling
Any modeling problem requires clean and accurate and hence, data preprocessing is essential before training a machine learning model. Add support for data preprocessing methods. Users should be able to call these methods on their CSV dataset before initiating the training of the customized model.

### Additional Models
Expand the project to support any other type of machine learning models. Examples of possible models include but are not limited to Support Vector Machines, Recurrent Neural Networks, Linear and Logistic Regression.

## Contributing Workflow
#### Fork the repo
To fork the repository you need to have a GitHub account. Once you have an account you can click the fork button up top. Then clone the fork

    git clone https://github.com/{username}/ModeLite.git
#### Add a remote
    git remote add upstream https://github.com/pavi114/ModeLite.git
#### Create feature branch
    git checkout -b {branch_name}
#### Make changes to the code and Test the changes
After making changes, commit it with meaningful commit messages.

    git add [changed_files]
    git commit -m {commit_msg}

#### Push changes to your fork 
    git push origin {branch_name}

#### Give pull request
Create a pull request from your feature branch to the upstream master.
#### Code review and Merge
Pull requests will be reviewed and merged if everything goes well.

Happy Coding!