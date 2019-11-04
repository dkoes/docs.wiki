Whether you're training your model locally or on the cluster, it's important to be able to monitor its progress and performance over time. A recently developed tool called Weights & Biases represents a solution that automatically generates arbitrary loss/metric plots and is accessible on the web.

## Logging Metrics

To record metrics, follow the documentation [here.](https://docs.wandb.com/quickstart)

## To visualize chemical data

Weights and Biases allows the recording of arbitrary 3D object files. While training a model, if you'd like to visualize some chemical data (i.e. PDB file), you can use PyMol's Python API to load the PDB file and then export it to a 3D object file (i.e. `.gltf`).

The preferred 3D object file format is GLTF. In order to export a PyMol session to GLTF, we must install the alpha version of Pymol from Schrodinger, along with a library they've ported that helps with the conversion. To install this version of PyMol with `conda`, do the following:

```
conda install -c schrodinger/label/alpha pymol --force-reinstall
conda install -c schrodinger collada2gltf
```

Now that you have the prerequisites, you can record during training any filetype that is loadable by PyMol. Given a PDB file saved at `pdb_path`:
```python
import pymol
import wandb

# Load the PDB file into PyMol and convert it to gltf
pymol.cmd.load(pdb_path, "some_label")
pymol.cmd.save(pdb_path.replace("pdb", "gltf"), quiet=True)
pymol.cmd.delete("all") # clears pymol session

# Log the 3D object file with weights and biases
wandb.log({"structure": wandb.Object3D(pdb_path.replace("pdb", "gltf"))})

```
![](https://dl.boxcloud.com/d/1/b1!itD-HKuVi8RUJ2H43sl0vJKUSQ6andfu0ZuIr0kX5WQFnSQ0L4qg1OQ-vp3JwucF7hk7LeigqCP05oK9iCQsl_9ykDRqf9W33PKrIUUxuXPuvQSnc93uthMm72g6D55guCGIsBF3Hjexhq3Zq3WE54NQc5Qg5Y3Fasb2jfhWR8UzW_J-evbFdGfxaoWy1P492Cjz7i9VmnKv-hWJczP7M06qmF7BRSl4I_hv7y1MIX9DzdkV6MwODOK0XnUvyUM3NS3wS3rJ1W3SCM03lqAKlLE_bd2BpDDxjqhdOPJYIUSPC1G7tOTJrR9fxruKPq2wcnqhkdU6FwjwGp9rA9-Ec19pu1vKqbYQFhkpC7JvGmp52l0uzQ60b4U3s-NphUcHXQbuVG3cdEFLtQqkxmwvGdEqbcJ4YM5O6q2xOnxEmZZiffVDJfTatNWwg--kqtDTeEv0X-PWzwiG8U8dLIhbKtjhY0LjMn4Xcih1LZ2Xsbt5rarHY8BRz27sl0DR7fDuSnPwU1XYh1x-Uf8Mc8S6awceHegg43TOtW0pyvSZpRZ7smVDpJQMAldCjJ5SuwXTnX7nKOhxxjGwuhcjNOa7HoAk2a_3bwwQE_TJ9L8ICNirBPNM-aUyk1reXjtp2J986dQTM10WL-_tf6vz4l6_PJv_V0uVLzHbU_jhSTKohhw7LfE1tob_HXs5AvZuBTtgABx9Umo9lBAC3wuBevT4rKlJSM3nMWmlfO1x2dOB9iKpOgu87H5AofgnSVRc9jpZzjIqNegfxh4y3jpP0yN8bBWxfmdbP3prTkXOeUpYF9dkQmnFQ1te4yhG4CvL8vUWzE-yXwFyq9AgQ7GHzuN47LkiV5gfjb9moDq5doO5K8imaUNGgAaAtNqrEJgHUEHZM8a4b-ZELXrDlRqob1rw7A34L7_xg6x4MP_8fe5lvlMEEooRL_TbLL9xa2qxCteAUSLCZ3deMeoTRqu32T7K3cut3Ljw7E4iJJwMY5VIvEJ-fCf6uX1sznQ7oGqrDu1Yu_B5qNofKI33qne9axY1XoRLPYgmc1-sYD13RueF5Xue_TTqFmF0yQ-Z8ATNx_e7aTdpbV6TT3NKcleCYMbfqSTfUSs8D4b-XvcwINPsn0K89vi05ALR7799O9r1YJ-x_weTtPTbkUJElMtn0DXORRU8GSlbbTodO5JjXPO0SWtm-pTBW0LgXsPUlJi3U_SsYKACfxdLEvXZ1qTZ5gUlKeDM3rPqaiI67UReIy8qNOAK5i3KdxPcqu9U3qCFfXIKkZCt7TZzLsK65_j0mmp6jjt-CzigLd8ddWME27KjJXthccvqjQuA1oGHEw2qxr7v7Qy6iVAFFlf7mboKk9YNwZSyUe4hGzWxsJmbofKuqOHirdDlNyq3_DKHeH_ygLLgSPWjg6US0gwJTD407Uv_t-0Tm_bnhuCQ1ONf/download)

 