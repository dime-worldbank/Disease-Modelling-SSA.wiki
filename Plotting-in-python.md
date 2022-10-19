Hi everyone, to help with everyone's plotting for the model I thought I'd include a couple of guides on plotting in python, specifically using matplotlib.

Basic line plot:
```python
# Create dummy data
x = np.linspace(0, np.pi * 3, 100)
y = np.sin(x)
# Plot with the basic line function
plt.plot(x, y, color='r', alpha=0.3)
# Create graph labels
plt.xlabel('x')
plt.ylabel('sin(x)')
plt.title('A riveting sine wave')
# Set the max and minimum values shown on the x and y axis
plt.ylim([- 1.5, 1.5])
plt.xlim([0, 10])
# save the figure
plt.show()
plt.clf()
```