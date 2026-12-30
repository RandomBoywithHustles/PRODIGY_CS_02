import numpy as np
from PIL import Image


def process_image(image_path, output_path, key, mode="encrypt"):
    # Load image and convert to RGB array
    img = Image.open(image_path).convert("RGB")
    pixels = np.array(img, dtype=np.uint8)
    original_shape = pixels.shape

    # Flatten array to a 1D list of pixels (N, 3) for easy swapping
    flat_pixels = pixels.reshape(-1, 3)
    num_pixels = flat_pixels.shape[0]

    # Generate a reproducible random permutation based on the key
    rng = np.random.default_rng(seed=key)
    permutation = rng.permutation(num_pixels)

    # Derive an 8-bit XOR mask from the key (0-255)
    xor_mask = key % 256

    if mode == "encrypt":
        # 1. Swap pixel positions
        shuffled_pixels = flat_pixels[permutation]
        # 2. Apply bitwise XOR to RGB values
        processed_pixels = shuffled_pixels ^ xor_mask

    elif mode == "decrypt":
        # 1. Reverse the bitwise XOR operation
        unxored_pixels = flat_pixels ^ xor_mask
        # 2. Restore original pixel positions using inverse permutation
        inverse_permutation = np.argsort(permutation)
        processed_pixels = unxored_pixels[inverse_permutation]
    else:
        raise ValueError("Mode must be 'encrypt' or 'decrypt'.")

    # Reshape back to original image dimensions and save
    result_array = processed_pixels.reshape(original_shape)
    result_img = Image.fromarray(result_array)
    result_img.save(output_path)
    print(f"Success! Image {mode}ed and saved to '{output_path}'.")


if __name__ == "__main__":
    print("--- Simple Pixel Image Encryptor ---")
    choice = input("Type 'E' to Encrypt or 'D' to Decrypt: ").strip().upper()
    in_path = input("Enter input image path (e.g., photo.png): ").strip()
    out_path = input("Enter output image path (e.g., output.png): ").strip()

    try:
        secret_key = int(input("Enter a numeric secret key (e.g., 12345): "))
        if choice == "E":
            process_image(in_path, out_path, secret_key, mode="encrypt")
        elif choice == "D":
            process_image(in_path, out_path, secret_key, mode="decrypt")
        else:
            print("Invalid choice. Please enter 'E' or 'D'.")
    except FileNotFoundError:
        print("Error: The input file was not found.")
    except ValueError as e:
        print(f"Error: {e}")
