```python
image = pyvips.Image.new_from_file(sys.argv[1])
low = image.percent(5)
high = image.percent(95)
image = (image - low) * (255 / (high - low))
image.write_to_file(sys.argv[2])
```