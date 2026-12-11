
module logic_testbench;

reg reset, enable, input_a, input_b;
wire expected_output;
integer i;

logic_design uut (
    .reset(reset),
    .enable(enable),
    .input_a(input_a),
    .input_b(input_b),
    .expected_output(expected_output)
);

initial begin
    $display("TESTBENCH STARTED");
    $display("Reset Enable A B | Output");

    for (i = 0; i < 16; i = i + 1) begin
        {reset, enable, input_a, input_b} = i;
        #10;
        $display("%b %b %b %b | %b",
        reset, enable, input_a, input_b, expected_output);
    end

    $display("Simulation completed");
    $finish;
end

endmodule
