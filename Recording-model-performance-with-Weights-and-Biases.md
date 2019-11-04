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
![](https://dl.boxcloud.com/api/2.0/internal_files/551664294982/versions/584751386182/representations/png_paged_2048x2048/content/1.png?access_token=1!5yGT5ayfXJZVNPjZL8cjrjXOSRGwbKZGPs8WLhK8h5cXtPT71iiY5FF9Ns4R5I8a2FcGo91FSqGyTRzPbEHWmq7_p9DPVNydJrtJuK7SLryKccCDnNJf9QiLn3__Y7FpbuEOyhgGYqegG2AtIs_MrMjTTNJNO8WEgwk4Wvm5F1cxcFw2hLHxDkKPnu5zngHVI_SieVTPK9fP3PbnzPIPzZvsV5E8_9i2ky0f_xY9pwwhW3Adm7W5PkelAtdrIG3tRS2UqrY18upAyOSNHukoSAs6C0q7bvBz9ir6euNkCDMXz61jEajt1KMy7rHoGTlbSOkf8bG3EYgCF9AlSESqWwss0mjG_GIYuGjuCtUtJajKUTT0shMvKU3Va-r5kp7F8_q9vYgXQBYcIkCw3szBpbXZ4EgtVuvr0VVjgIUefT4WIIDYbgpqgjHvDWZ0dDNyvxUYoMkge-mtnqJrOj_xv32byGyFlwr6c4I1JY5kYdXXgDXiOj_PGbex88S9OVwaa-YWxiq6KQN0-ru0RnTjni5vTD93neeNW3tL56P-iO72va_m4WVrUZpOYGxALf8ptw..&box_client_name=box-content-preview&box_client_version=2.23.0)

 