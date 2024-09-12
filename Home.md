# Installing pip module from eval branch

    pip install git+https://github.com/sriharshav/landingai-python.git@eval

## Examples
```
import os
import time
from dotenv import load_dotenv
from landingai.data_management import Media, Metadata
from landingai.data_management.client import LandingLens
# Load the environment variables
load_dotenv()

def user_task_media_label_batch(taskId):
    try:
        response = landing_lens._api(
            route_name="user_task_media_label_batch",
            params={"taskId": taskId}
        )
        task_media_ids = [media["id"] for media in response["data"]]
        return task_media_ids
    except Exception as e:
        print("Error getting user_task_media_label_batch")

def remove_all_metadata_exceptbb_epanded():
    for media in my_aie['medias']:
        print("Updating metadata for media id: ", media["id"])
        try:
            response = landing_lens._api(
                route_name="metadata_update",
                data={"projectId": int(os.getenv("LAI_PROJECT_ID")), "objectId": media["id"], "objectType": "media",
                    "metadata": {"35586": True}}
            )
            time.sleep(0.5)
        except Exception as e:
            print("Error updating metadata for media id: ", media["id"])

def set_reset_meta_data(media_ids, metadata_with_ids):
    for media_id in media_ids:
        print("Setting metadata for media id: ", media_id)
        try:
            response = landing_lens._api(
                route_name="metadata_update",
                data={"projectId": int(os.getenv("LAI_PROJECT_ID")), "objectId": media_id, "objectType": "media",
                    "metadata": metadata_with_ids}
            )
            time.sleep(0.5)
        except Exception as e:
            print("Error updating metadata for media id: ", media_id)

def update_bb_expanded(media_ids):
    # Set expanded bounding box to True
    metadata_client.update(media_ids=media_ids, ExpandedBB=True)

# main
if __name__ == "__main__":
    # Media
    media_client = Media(int(os.getenv("LAI_PROJECT_ID")),
                        os.getenv("LAI_API_KEY"))
    # LandingLens
    landing_lens = LandingLens(
        int(os.getenv("LAI_PROJECT_ID")), os.getenv("LAI_API_KEY"))
    # Metadata
    metadata_client = Metadata(int(os.getenv("LAI_PROJECT_ID")), os.getenv("LAI_API_KEY"))

    # Get all media with AIE = User
    my_aie = media_client.ls(0, 1000, AIE="User")
    print("Returned count: ", my_aie['count'])
    my_media_ids = [media["id"] for media in my_aie['medias']]
    
    # use task id to get all media of task by batch    
    # task_media_ids = user_task_media_label_batch(taskId=35504)
    set_reset_meta_data(my_media_ids, metadata_with_ids={"35586": True}) #, "35619": "User"})

    # remove_all_metadata_exceptbb_epanded()
    # update_bb_expanded(my_media_ids)
```