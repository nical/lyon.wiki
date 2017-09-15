## perf record -F 99 target/release/fill_bench logo_flattening

```
  28.72%  fill_bench  fill_bench         [.] <lyon_bezier::flatten_cubic::Flattened as core::iter::iterator::Iterator>::next
  14.27%  fill_bench  fill_bench         [.] lyon_bezier::flatten_cubic::find_cubic_bezier_inflection_points
  14.22%  fill_bench  fill_bench         [.] <lyon_path_iterator::path_iterator::Flattened<Iter> as core::iter::iterator::Iterator>::next
  11.13%  fill_bench  fill_bench         [.] lyon_bezier::flatten_cubic::no_inflection_flattening_step
   8.05%  fill_bench  libm-2.25.so       [.] __hypotf_finite
   7.70%  fill_bench  ld-2.25.so         [.] memcmp
   4.82%  fill_bench  fill_bench         [.] fill_bench::logo_flattening
   4.74%  fill_bench  fill_bench         [.] <lyon_path::path::Iter<'l> as core::iter::iterator::Iterator>::next
   3.17%  fill_bench  libm-2.25.so       [.] __hypotf
   1.60%  fill_bench  [kernel.kallsyms]  [k] account_user_time
   1.58%  fill_bench  fill_bench         [.] lyon_bezier::flatten_cubic::Flattened::new
   0.01%  perf        [kernel.kallsyms]  [k] intel_pmu_handle_irq
   0.00%  perf        [kernel.kallsyms]  [k] native_write_msr
```

## perf record -F 99 ../../target/release/fill_bench logo_tess_only

```
  34.11%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::tessellate_events
  19.62%  fill_bench  fill_bench         [.] lyon_bezier::utils::directed_angle2
   8.10%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::MonotoneTessellator::vertex
   7.38%  fill_bench  ld-2.25.so         [.] __tunables_init
   6.49%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::check_intersections
   6.48%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::insert_edge
   3.24%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::debug_check_sl
   3.22%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::compare_edge_against_position
   1.63%  fill_bench  libm-2.25.so       [.] __fmaxf
   1.63%  fill_bench  fill_bench         [.] <usize as sid::ToUsize>::to_usize
   1.62%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::end_span
   1.62%  fill_bench  [kernel.kallsyms]  [.] native_irq_return_iret
   1.62%  fill_bench  fill_bench         [.] fminf@plt
   1.62%  fill_bench  libm-2.25.so       [.] __fminf
   1.62%  fill_bench  fill_bench         [.] fmaxf@plt
   0.01%  perf        [kernel.kallsyms]  [k] native_write_msr
```

## perf record -F 500 ../../target/release/fill_bench logo_tess_only

```
  31.42%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::tessellate_events
  31.42%  fill_bench  fill_bench         [.] lyon_bezier::utils::directed_angle2
  12.57%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::check_intersections
   6.28%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::MonotoneTessellator::vertex
   6.28%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::FillTessellator::insert_edge
   6.28%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::ActiveEdge::merge_vertex
   4.21%  fill_bench  fill_bench         [.] fmaxf@plt
   1.53%  fill_bench  fill_bench         [.] lyon_tessellation::geometry_builder::VertexId::offset
   0.00%  fill_bench  libc-2.25.so       [.] intel_check_word
   0.00%  fill_bench  libc-2.25.so       [.] __memmove_avx_unaligned_erms
   0.00%  fill_bench  fill_bench         [.] fminf@plt
   0.00%  fill_bench  fill_bench         [.] lyon_tessellation::path_fill::compare_edge_against_position
   0.00%  fill_bench  [kernel.kallsyms]  [k] setup_arg_pages
   0.00%  perf        [kernel.kallsyms]  [k] native_write_msr
```
