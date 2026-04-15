# Programming-fundamentals1

Basic Script
using UnityEngine;

public class Example : MonoBehaviour
{
  void Start() { }

  void Update() { }
}

Moving a GameObject
void Update()
{
  transform.position += new Vector3(1, 0, 0) * Time.deltaTime;
}


Changing Color
GetComponent<Renderer>().material.color = Color.red;
