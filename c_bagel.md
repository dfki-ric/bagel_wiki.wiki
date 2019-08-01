# C-Bagel

The `c-bagel` library allows the execution of Bagel graphs via the C programming language. A simple example
loading a Bagel graph from the defined [Bagel file format](bagel-format) is given as follows:

```
int main(int argc, char *argv[]) {
  bg_error err;
  bg_graph *graph;
  size_t num_inputs, num_outputs, num_edges;

  err = bg_graph_alloc(&graph, "test-graph");
  if(err != bg_SUCCESS) { return -1; }
  bg_graph_from_yaml_file("test-graph.yml", graph);
  if(err != bg_SUCCESS) { return -1; }

  bg_graph_get_input_nodes(graph, 0, &num_inputs);
  bg_graph_get_output_nodes(graph, 0 &num_outputs);

  bg_node_id_t input_ids[num_inputs];
  bg_graph_get_input_nodes(graph, input_ids, &num_inputs);

  bg_node_id_t output_ids[num_outputs];
  bg_graph_get_output_nodes(graph, output_ids, &num_outputs);

  /* generate edges to input nodes */
  err = bg_graph_get_edge_cnt(graph, false, &num_edges);
  if(err != bg_SUCCESS) { return -1; }

  size_t input_edge_ids[num_inputs];
  for(size_t i=0; i<num_inputs; ++i) {
    size_t edge_id = i + num_edges + 1;
    input_edge_ids[i] = edge_id;
    err = bg_graph_create_edge(graph, 0, 0, input_ids[i], 0, 1., edge_id);
    if(err != bg_SUCCESS) { return -1; }
  }

  /* set some input values */
  for(size_t i=0, i<num_inputs; ++i) {
    err = bg_edge_set_value(graph, input_edge_ids[i], 1.0);
    if(err != bg_SUCCESS) { return -1; }
  }

  /* evaluate graph */
  err = bg_graph_evaluate(graph);
  if(err != bg_SUCCESS) { return -1; }

  /* read output values */
  for(size_t i=0; i<num_outputs; ++i) {
    bg_real value;
    err = bg_graph_get_output(graph, output_ids[i], 0, &value);
    if(err != bg_SUCCESS) { return -1; }
    printf("output %lu: %g\n", i, value);
  }

  return 0;
}
```
